**CATIA 轉 2D 圖檔**真的是線割現場的大魔王！CATIA 匯出的圖最常出現 5 種暗坑：
1. **重疊線極多**（3D 投影下來常有 2～4 條線疊在一起）。
2. **圓弧/圓被轉成 `SPLINE` 或 `ELLIPSE`**（肉眼看像圓弧，進 CAM 才報錯）。
3. **微斷口與微小廢線**（切線交接處差 `0.001mm` 或藏著 `0.0005mm` 的碎線）。
4. **反轉法向量 / 空間線**（部分圓弧的 Z 軸方向是倒的 `(0, 0, -1)`，或線段飄在 Z≠0）。
5. **整張視圖被包成圖塊（`INSERT`）**，沒炸開前選不到裡面的線。

既然你晚上上班才能實測，我先幫你寫好**第一版「CATIA 轉檔 → iCAD 2008 專用體檢工具包」（`wedm_v1.lsp`）**。全程 **100% 純傳統 AutoLISP（零 `vl-*` 函式）**，已針對 CATIA 常見的反轉圓弧座標做了處理。

—

### 今晚可直接測試的 4 個指令（全部包在同一個檔案裡）

* **`WSCAN`（CATIA 一鍵體檢）**：滑鼠框選要加工的區域（會自動忽略標註、文字、剖面線），一次幫你做完：
  1. 提醒選區內有沒有未炸開的**圖塊（INSERT）**。
  2. 抓出所有 **`SPLINE` / `ELLIPSE`**，用**洋紅色圓圈**標在 `CHK_SPLINE` 圖層。
  3. 統計 **Z≠0（空間線）**數量。
  4. 詢問是否自動清理**完全重疊線**與**長度 `< 0.002mm` 的微小廢線**。
  5. 掃描所有未閉合的**微斷口（容差 `0.0005mm`）**畫上**紅圈**，以及 **T 字分岔/多餘重疊交點**畫上**黃圈**（都在 `CHK_GAP` 圖層）。
* **`WZ0`（一鍵拍平 Z=0）**：如果 `WSCAN` 回報有空間線，框選後直接把 Z 座標歸零。
* **`WNUM`（封閉輪廓數量核對與編號）**：框選已閉合的輪廓（圓 + 閉合多段線），自動照「上到下、左到右」順序在 `CHK_NUM` 圖層打上編號 `1, 2, 3...` 並回報總數。
* **`WCLR`（一鍵清除所有檢查圓圈與編號）**：把 `CHK_GAP`、`CHK_SPLINE`、`CHK_NUM` 裡的臨時標記一次刪光，完全不傷原圖。

—

### 程式碼：`wedm_v1.lsp`

```lisp
;;; ====================================================================
;;; WEDM / CATIA 圖面淨化體檢工具包 v1.0 (iCAD 2008 純 AutoLISP 相容版)
;;; 指令: WSCAN (體檢/清重疊/抓斷口/抓Spline)
;;;       WZ0   (拍平Z=0)
;;;       WNUM  (封閉輪廓統計與編號)
;;;       WCLR  (清除所有臨時檢查標記)
;;; 存檔請務必使用 ANSI (Big5) 編碼！
;;; ====================================================================

;;; --- 基礎工具函式 —
(defun _pt-eq (p1 p2 tol)
  (<= (distance p1 p2) tol)
)

(defun _is-flat-norm (ed / nv)
  (setq nv (cdr (assoc 210 ed)))
  (or (null nv) (> (abs (caddr nv)) 0.9999))
)

(defun _mk-circle (pt rad lay col)
  (entmake
    (list
      '(0 . “CIRCLE”)
      (cons 8 lay)
      (cons 62 col)
      (cons 10 pt)
      (cons 40 rad)
    )
  )
)

(defun _mk-text (pt str h lay col)
  (entmake
    (list
      '(0 . “TEXT”)
      (cons 8 lay)
      (cons 62 col)
      (cons 10 pt)
      (cons 11 pt)
      (cons 40 h)
      (cons 1 str)
      '(72 . 1)
      '(73 . 2)
    )
  )
)

;;; 取得 LWPOLYLINE 所有頂點的 WCS 3D 座標
(defun _lw-pts (ed en / elev pts item p)
  (setq elev (cdr (assoc 38 ed)))
  (if (null elev) (setq elev 0.0))
  (setq pts nil)
  (foreach item ed
    (if (= (car item) 10)
      (progn
        (setq p (cdr item))
        (setq pts (cons (trans (list (car p) (cadr p) elev) en 0) pts))
      )
    )
  )
  (reverse pts)
)

;;; 取得 ARC 的 WCS 資訊: (中心 半徑 起點 終點 中點 弧長)
(defun _arc-info (ed en / c_ocs r a1 a2 da amid c_wcs sp ep mp)
  (setq c_ocs (cdr (assoc 10 ed))
        r     (cdr (assoc 40 ed))
        a1    (cdr (assoc 50 ed))
        a2    (cdr (assoc 51 ed))
        da    (- a2 a1)
  )
  (if (<= da 0.0) (setq da (+ da (* 2.0 pi))))
  (setq amid  (+ a1 (* 0.5 da))
        c_wcs (trans c_ocs en 0)
        sp    (trans (polar c_ocs a1 r) en 0)
        ep    (trans (polar c_ocs a2 r) en 0)
        mp    (trans (polar c_ocs amid r) en 0)
  )
  (list c_wcs r sp ep mp (* r da))
)

;;; 端點計數桶 (用於偵測斷口與T字分岔)
(defun _add-endpt (pt buckets tol / found res b bp)
  (setq found nil res nil)
  (foreach b buckets
    (setq bp (car b))
    (if (and (not found)
             (<= (abs (- (car pt) (car bp))) tol)
             (<= (abs (- (cadr pt) (cadr bp))) tol)
             (<= (distance pt bp) tol))
      (progn
        (setq res (cons (list bp (1+ (cadr b))) res))
        (setq found T)
      )
      (setq res (cons b res))
    )
  )
  (if (not found)
    (setq res (cons (list pt 1) res))
  )
  res
)

;;; 檢查重疊 (LINE / ARC / CIRCLE)
(defun _is-dup-line (p1 p2 lst tol / found it q1 q2)
  (setq found nil)
  (foreach it lst
    (if (not found)
      (progn
        (setq q1 (car it) q2 (cadr it))
        (if (or (and (_pt-eq p1 q1 tol) (_pt-eq p2 q2 tol))
                (and (_pt-eq p1 q2 tol) (_pt-eq p2 q1 tol)))
          (setq found T)
        )
      )
    )
  )
  found
)

(defun _is-dup-arc (c r sp ep mp lst tol / found it)
  (setq found nil)
  (foreach it lst
    (if (not found)
      (if (and (_pt-eq c (nth 0 it) tol)
               (<= (abs (- r (nth 1 it))) tol)
               (_pt-eq mp (nth 4 it) tol)
               (or (and (_pt-eq sp (nth 2 it) tol) (_pt-eq ep (nth 3 it) tol))
                   (and (_pt-eq sp (nth 3 it) tol) (_pt-eq ep (nth 2 it) tol))))
        (setq found T)
      )
    )
  )
  found
)

(defun _is-dup-cir (c r lst tol / found it)
  (setq found nil)
  (foreach it lst
    (if (not found)
      (if (and (_pt-eq c (car it) tol)
               (<= (abs (- r (cadr it))) tol))
        (setq found T)
      )
    )
  )
  found
)

;;; 迭代式排序 (上到下、左到右，避免舊版遞迴爆堆疊)
(defun _sort-contours (lst rowtol / sorted item placed cur res)
  (setq sorted nil)
  (foreach item lst
    (setq placed nil res nil cur sorted)
    (while cur
      (if (and (not placed)
               (or (> (- (cadr (car item)) (cadr (car (car cur)))) rowtol)
                   (and (<= (abs (- (cadr (car item)) (cadr (car (car cur))))) rowtol)
                        (< (car (car item)) (car (car (car cur)))))))
        (progn
          (setq res (cons item res))
          (setq placed T)
        )
      )
      (setq res (cons (car cur) res))
      (setq cur (cdr cur))
    )
    (if (not placed)
      (setq res (cons item res))
    )
    (setq sorted (reverse res))
  )
  sorted
)

;;; ====================================================================
;;; 指令 1: WSCAN - CATIA 轉檔圖面體檢 (斷口 / 重疊 / 廢線 / Spline / Z軸)
;;; ====================================================================
(defun c:WSCAN (/ ss ans i en ed typ dup_tol gap_tol tiny_tol mrad
                  cnt_ins cnt_spl cnt_ell cnt_z cnt_tiny cnt_dup cnt_gap cnt_br
                  seen_l seen_a seen_c buckets
                  p1 p2 c r info pts closed b pt_s)
  (setq dup_tol  0.001   ;; 重疊判定容差 (mm)
        gap_tol  0.0005  ;; 端點接合判定容差 (mm)
        tiny_tol 0.002   ;; 微小廢線門檻 (mm)
        mrad     2.0     ;; 標記圓圈半徑 (mm，可視圖面大小自行修改)
  )
  (princ "\n請框選要檢查的加工輪廓 (會自動忽略標註與文字): “)
  (setq ss (ssget '((0 . "LINE,ARC,CIRCLE,LWPOLYLINE,SPLINE,ELLIPSE,INSERT"))))
  (if (not ss)
    (princ "\n未選取到有效幾何圖元。”)
    (progn
      (initget "Y N”)
      (setq ans (getkword "\n發現重疊線或微小廢線(<0.002mm)時是否自動刪除? [Y/N] <Y>: “))
      (if (null ans) (setq ans "Y”))

      (setq i 0
            cnt_ins 0 cnt_spl 0 cnt_ell 0 cnt_z 0
            cnt_tiny 0 cnt_dup 0 cnt_gap 0 cnt_br 0
            seen_l nil seen_a nil seen_c nil buckets nil
      )
      (princ "\n掃描處理中，請稍候...”)

      (repeat (sslength ss)
        (setq en  (ssname ss i)
              ed  (entget en)
              typ (cdr (assoc 0 ed))
        )
        (cond
          ;; 1. 圖塊警告
          ((= typ “INSERT”)
           (setq cnt_ins (1+ cnt_ins))
          )

          ;; 2. SPLINE 標記 (洋紅色 = 6)
          ((= typ “SPLINE”)
           (setq cnt_spl (1+ cnt_spl))
           (setq pt_s (cdr (assoc 10 ed)))
           (if (null pt_s) (setq pt_s (cdr (assoc 11 ed))))
           (if pt_s (_mk-circle pt_s mrad "CHK_SPLINE" 6))
          )

          ;; 3. ELLIPSE 標記 (洋紅色 = 6)
          ((= typ “ELLIPSE”)
           (setq cnt_ell (1+ cnt_ell))
           (setq pt_s (cdr (assoc 10 ed)))
           (if pt_s (_mk-circle pt_s mrad "CHK_SPLINE" 6))
          )

          ;; 4. LINE 處理
          ((= typ “LINE”)
           (setq p1 (cdr (assoc 10 ed))
                 p2 (cdr (assoc 11 ed))
           )
           (if (or (> (abs (caddr p1)) 0.0001) (> (abs (caddr p2)) 0.0001))
             (setq cnt_z (1+ cnt_z))
           )
           (cond
             ((< (distance p1 p2) tiny_tol)
              (setq cnt_tiny (1+ cnt_tiny))
              (if (= ans "Y") (entdel en))
             )
             ((_is-dup-line p1 p2 seen_l dup_tol)
              (setq cnt_dup (1+ cnt_dup))
              (if (= ans "Y") (entdel en))
             )
             (T
              (setq seen_l (cons (list p1 p2) seen_l))
              (setq buckets (_add-endpt p1 buckets gap_tol))
              (setq buckets (_add-endpt p2 buckets gap_tol))
             )
           )
          )

          ;; 5. ARC 處理
          ((= typ “ARC”)
           (setq info (_arc-info ed en))
           (if (or (> (abs (caddr (nth 2 info))) 0.0001)
                   (> (abs (caddr (nth 3 info))) 0.0001))
             (setq cnt_z (1+ cnt_z))
           )
           (cond
             ((< (nth 5 info) tiny_tol)
              (setq cnt_tiny (1+ cnt_tiny))
              (if (= ans "Y") (entdel en))
             )
             ((_is-dup-arc (nth 0 info) (nth 1 info) (nth 2 info) (nth 3 info) (nth 4 info) seen_a dup_tol)
              (setq cnt_dup (1+ cnt_dup))
              (if (= ans "Y") (entdel en))
             )
             (T
              (setq seen_a (cons info seen_a))
              (setq buckets (_add-endpt (nth 2 info) buckets gap_tol))
              (setq buckets (_add-endpt (nth 3 info) buckets gap_tol))
             )
           )
          )

          ;; 6. CIRCLE 處理
          ((= typ “CIRCLE”)
           (setq c (trans (cdr (assoc 10 ed)) en 0)
                 r (cdr (assoc 40 ed))
           )
           (if (> (abs (caddr c)) 0.0001) (setq cnt_z (1+ cnt_z)))
           (cond
             ((< r (* 0.5 tiny_tol))
              (setq cnt_tiny (1+ cnt_tiny))
              (if (= ans "Y") (entdel en))
             )
             ((_is-dup-cir c r seen_c dup_tol)
              (setq cnt_dup (1+ cnt_dup))
              (if (= ans "Y") (entdel en))
             )
             (T
              (setq seen_c (cons (list c r) seen_c))
             )
           )
          )

          ;; 7. LWPOLYLINE 處理
          ((= typ “LWPOLYLINE”)
           (setq pts (_lw-pts ed en))
           (if (and pts (> (abs (caddr (car pts))) 0.0001))
             (setq cnt_z (1+ cnt_z))
           )
           (if (>= (length pts) 2)
             (progn
               (setq closed (or (= (logand (cdr (assoc 70 ed)) 1) 1)
                                (_pt-eq (car pts) (last pts) gap_tol)))
               (if (not closed)
                 (progn
                   (setq buckets (_add-endpt (car pts) buckets gap_tol))
                   (setq buckets (_add-endpt (last pts) buckets gap_tol))
                 )
               )
             )
           )
          )
        )
        (setq i (1+ i))
      )

      ;; 標記斷口 (紅圈=1) 與 T字分岔點 (黃圈=2)
      (foreach b buckets
        (cond
          ((= (cadr b) 1)
           (setq cnt_gap (1+ cnt_gap))
           (_mk-circle (car b) mrad "CHK_GAP” 1)
          )
          ((>= (cadr b) 3)
           (setq cnt_br (1+ cnt_br))
           (_mk-circle (car b) (* mrad 0.75) "CHK_GAP” 2)
          )
        )
      )

      ;; 輸出體檢報告
      (princ "\n================ WSCAN 體檢報告 ================“)
      (if (> cnt_ins 0)
        (princ (strcat "\n[注意] 發現 " (itoa cnt_ins) " 個圖塊(INSERT)，請先炸開(EXPLODE)再掃描！”))
      )
      (princ (strcat "\n- 樣條曲線(SPLINE): " (itoa cnt_spl) " 條 / 橢圓(ELLIPSE): " (itoa cnt_ell) " 條 (已標洋紅圈於 CHK_SPLINE)”))
      (princ (strcat "\n- 空間線(Z不為0): " (itoa cnt_z) " 條" (if (> cnt_z 0) " <-- 請執行 WZ0 拍平" "”)))
      (princ (strcat "\n- 微小廢線(<0.002mm): " (itoa cnt_tiny) " 條" (if (= ans "Y") " (已刪除)" " (未刪除)”)))
      (princ (strcat "\n- 完全重疊線: " (itoa cnt_dup) " 條" (if (= ans "Y") " (已刪除)" " (未刪除)”)))
      (princ (strcat "\n- 未閉合斷口端點: " (itoa cnt_gap) " 處 (紅圈於 CHK_GAP)”))
      (princ (strcat "\n- 分岔/T字交點(>=3線相交): " (itoa cnt_br) " 處 (黃圈於 CHK_GAP)”))
      (princ "\n================================================“)
      (princ "\n提示: 檢查完畢可輸入 WCLR 一鍵清除所有標記圓圈。”)
    )
  )
  (princ)
)

;;; ====================================================================
;;; 指令 2: WZ0 - 拍平選取圖元的 Z 座標歸零
;;; ====================================================================
(defun c:WZ0 (/ ss i en ed typ p1 p2 elev cnt_fix cnt_skip)
  (princ "\n請框選要拍平 Z=0 的圖元: “)
  (setq ss (ssget '((0 . "LINE,ARC,CIRCLE,LWPOLYLINE"))))
  (if (not ss)
    (princ "\n未選取到圖元。”)
    (progn
      (setq i 0 cnt_fix 0 cnt_skip 0)
      (repeat (sslength ss)
        (setq en  (ssname ss i)
              ed  (entget en)
              typ (cdr (assoc 0 ed))
        )
        (cond
          ((= typ “LINE”)
           (setq p1 (cdr (assoc 10 ed))
                 p2 (cdr (assoc 11 ed))
           )
           (if (or (> (abs (caddr p1)) 0.00001) (> (abs (caddr p2)) 0.00001))
             (progn
               (setq ed (subst (list 10 (car p1) (cadr p1) 0.0) (assoc 10 ed) ed))
               (setq ed (subst (list 11 (car p2) (cadr p2) 0.0) (assoc 11 ed) ed))
               (entmod ed)
               (setq cnt_fix (1+ cnt_fix))
             )
           )
          )
          ((or (= typ "ARC") (= typ "CIRCLE”))
           (if (_is-flat-norm ed)
             (progn
               (setq p1 (cdr (assoc 10 ed)))
               (if (> (abs (caddr p1)) 0.00001)
                 (progn
                   (setq ed (subst (list 10 (car p1) (cadr p1) 0.0) (assoc 10 ed) ed))
                   (entmod ed)
                   (setq cnt_fix (1+ cnt_fix))
                 )
               )
             )
             (setq cnt_skip (1+ cnt_skip))
           )
          )
          ((= typ “LWPOLYLINE”)
           (if (_is-flat-norm ed)
             (progn
               (setq elev (cdr (assoc 38 ed)))
               (if (and elev (> (abs elev) 0.00001))
                 (progn
                   (setq ed (subst (cons 38 0.0) (assoc 38 ed) ed))
                   (entmod ed)
                   (setq cnt_fix (1+ cnt_fix))
                 )
               )
             )
             (setq cnt_skip (1+ cnt_skip))
           )
          )
        )
        (setq i (1+ i))
      )
      (princ (strcat "\n[完成] 已將 " (itoa cnt_fix) " 個圖元拍平至 Z=0。”))
      (if (> cnt_skip 0)
        (princ (strcat " (略過 " (itoa cnt_skip) " 個 3D 傾斜平面的圓/弧/多段線)”))
      )
    )
  )
  (princ)
)

;;; ====================================================================
;;; 指令 3: WNUM - 統計封閉輪廓數量並加上臨時編號 (1, 2, 3…)
;;; ====================================================================
(defun c:WNUM (/ ss th i en ed typ c pts closed minx maxx miny maxy p
                 items sorted num cnt_c cnt_p)
  (princ "\n請框選要核對數量的封閉輪廓 (僅統計圓與閉合多段線): “)
  (setq ss (ssget '((0 . "CIRCLE,LWPOLYLINE"))))
  (if (not ss)
    (princ "\n未選取到圓或閉合多段線。”)
    (progn
      (setq th (getreal "\n請輸入編號字高 <2.5>: “))
      (if (or (null th) (<= th 0.0)) (setq th 2.5))

      (setq i 0 items nil cnt_c 0 cnt_p 0)
      (repeat (sslength ss)
        (setq en  (ssname ss i)
              ed  (entget en)
              typ (cdr (assoc 0 ed))
        )
        (cond
          ((= typ “CIRCLE”)
           (setq c (trans (cdr (assoc 10 ed)) en 0))
           (setq items (cons (list c "C") items))
           (setq cnt_c (1+ cnt_c))
          )
          ((= typ “LWPOLYLINE”)
           (setq pts (_lw-pts ed en))
           (if (>= (length pts) 2)
             (progn
               (setq closed (or (= (logand (cdr (assoc 70 ed)) 1) 1)
                                (_pt-eq (car pts) (last pts) 0.001)))
               (if closed
                 (progn
                   (setq minx (car (car pts)) maxx minx
                         miny (cadr (car pts)) maxy miny)
                   (foreach p pts
                     (if (< (car p) minx) (setq minx (car p)))
                     (if (> (car p) maxx) (setq maxx (car p)))
                     (if (< (cadr p) miny) (setq miny (cadr p)))
                     (if (> (cadr p) maxy) (setq maxy (cadr p)))
                   )
                   (setq c (list (* 0.5 (+ minx maxx)) (* 0.5 (+ miny maxy)) 0.0))
                   (setq items (cons (list c "P") items))
                   (setq cnt_p (1+ cnt_p))
                 )
               )
             )
           )
          )
        )
        (setq i (1+ i))
      )

      (if (null items)
        (princ "\n選取範圍內沒有「已閉合」的輪廓。”)
        (progn
          (setq sorted (_sort-contours items (* th 2.0)))
          (setq num 1)
          (foreach p sorted
            (_mk-text (car p) (itoa num) th "CHK_NUM” 4)
            (setq num (1+ num))
          )
          (princ (strcat "\n[核對結果] 共 " (itoa (+ cnt_c cnt_p)) " 個封閉輪廓”
                         " (圓孔: " (itoa cnt_c) " 個 / 異形閉合孔: " (itoa cnt_p) " 個)”
                         "，已編號於 CHK_NUM 圖層。”))
        )
      )
    )
  )
  (princ)
)

;;; ====================================================================
;;; 指令 4: WCLR - 一鍵清除所有 CHK_* 檢查標記
;;; ====================================================================
(defun c:WCLR (/ ss i)
  (setq ss (ssget "X" '((8 . "CHK_GAP,CHK_SPLINE,CHK_NUM,CHECK_FAKE_DIM"))))
  (if (not ss)
    (princ "\n目前圖面沒有任何檢查標記。”)
    (progn
      (setq i 0)
      (repeat (sslength ss)
        (entdel (ssname ss i))
        (setq i (1+ i))
      )
      (princ (strcat "\n已清除 " (itoa (sslength ss)) " 個臨時檢查標記。”))
    )
  )
  (princ)
)

(princ "\n[WEDM 工具包 v1.0 已載入] 可用指令: WSCAN / WZ0 / WNUM / WCLR”)
(princ)
```

—

### 今晚去公司測試的 2 個小動作（測完我們就來做第二彈！）

1. **測試這份 `wedm_v1.lsp`**：
   * 複製到 Windows 記事本，存成 `wedm_v1.lsp`（**編碼選 ANSI**）。
   * 進 iCAD 2008 輸入 `APPLOAD` 載入，開一張平常 CATIA 轉出來的圖，試跑 `WSCAN`、`WZ0`、`WNUM`、`WCLR`，看有沒有報錯或哪裡需要微調。
2. **幫我確認 iCAD 2008 的 `DXFOUT` 指令列提示**（為了寫下一支「一鍵自動串接 + 另存 DXF 2004」）：
   * 在指令列依序輸入：
     1. `FILEDIA` → 輸入 `0`
     2. `DXFOUT` → 隨便給一個檔名如 `C:\test.dxf` → **幫我記下或拍下接下來指令列出現的選項文字**（例如有沒有 `Version` / `Objects` / `Entities` / `2004`）
     3. 測完記得把 `FILEDIA` 改回 `1`（不然開檔視窗會消失喔！）

確認沒問題後，下一階段我就直接幫你把最硬核的兩支補齊：**`WSPL`（CATIA 的 Spline / 橢圓依 `0.001mm` 弦高自動轉圓弧/多段線）** 與 **`WDXF`（一鍵自動串接閉合 + 原圖無損另存 DXF 2004）**！
