# WEDM 前沿製程：物理約束混合數位孿生（HDT）與 AI 現場泛化邊界

- **來源**：Gemini Canvas 分享文件 <https://share.gemini.google/dNfY0UsGL5Ht>（原始提問、日期與模型版本頁面未顯示）；內容為公開文獻整理，非公司機密
- **適用版本**：2026 年文獻整理；尚無已審查研究建立完全通過可靠性驗證的端到端全自動干預閉迴路
- **用途**：解析物理約束混合數位孿生（Physics-Informed Hybrid Digital Twin, HDT）與 EDM-AI 泛化邊界，拆解多感測器訊號物理、控制迴路延遲、封閉 CNC 架構限制，並給出四階段導入藍圖

> ⚠️ 數據警示：須區分「已公開驗證的實測基準」與「付費牆摘要宣稱數據」。HDT 核心論文全文屬付費牆，感測器採樣率、安裝位置與物理方程細節未公開；多數研究局限同機台、同材料、同資料域內預測，跨機台／跨材料／量產泛化證據稀缺。

## 核心概念 / 規格重點

- **純數據 AI 為何失靈**：WEDM 是微秒級高頻隨機電熱侵蝕，極間狀態受脈衝電源、線張力與振動、去離子水電導率、沖水排屑流場、工件厚度交互耦合。ANN／隨機森林黑箱映射常出現帳面 R² 高、上機給出違背物理常識參數的情況。
- **反例（Bano et al. 2026，AISI D2 8 mm）**：未加物理約束的模型在 ON = 14 μs 高能條件下預測 Ra 下降 59.54%（2.968 → 1.201 μm）且電極損耗率 TWR 暴跌 96.47%（6.695% → 0.236%）；實測 TWR 在 ON = 14 μs 實際暴增約 10 倍（ON ≤ 10 μs 的 0.25–0.55% 躍升至 5.23–6.695%）。
- **HDT 架構**：多感測器即時狀態感知（電流／電壓／聲發射 AE／溫度）＋物理邊界約束＋機器學習，避免推論與異常預警偏離放電熱物理。

### 三大核心文獻盤點

| 研究定位 | 論文 | 驗證狀態與核心數據 | 工程警訊 |
| :--- | :--- | :--- | :--- |
| 物理約束混合數位孿生 | Lakkundi & Kulkarni, Applied Soft Computing 198, 115267 (2026), DOI: 10.1016/j.asoc.2026.115267 | 書目已驗證、全文付費牆。AISI D2 共 36 組實驗：AE RMS 與 Ra 相關 r = 0.99、與 MRR r = 0.91；RF/ANN R² > 0.95；延遲 < 20 ms；MRR +4.9%、斷絲 -75%、表面變異 < 5% | 單一機台、單一材料、36 組實驗室成果；採樣率、安裝位置、物理方程須查全文才能複現 |
| EDM-AI 泛化批判回顧 | Koukha et al., Int. J. Adv. Manuf. Technol. (2026), DOI: 10.1007/s00170-026-19575-4 | 摘要已驗證。提出 EDM-AI 驗證階梯（EAVL），證據由「域內插值」分級至「前瞻性閉迴路實作」 | 絕大多數研究局限同機台同材料；跨域泛化證據極稀缺，無單一模型家族具普適優勢 |
| 物理約束 vs 純數據基準 | Bano et al., JMMP 10(11), 505 (2026), DOI: 10.3390/jmmp10110505（開放取用） | 全文已驗證（AISI D2 8 mm, L16）。LOOCV 下 RF 最佳：Ra R²=0.962（RMSE 0.124 μm）、MRR R²=0.927、Kerf R²=0.877（Quadratic Ridge 0.921） | 代理模型誤差（Ra RMSE 0.12–0.39 μm、切縫 4–10 μm）與宣稱最佳化幅度（Ra 1.3%、切縫 4.9%）同數量級，最佳解未經實機複驗 |

### 多感測器訊號物理

以引弧延遲時間 td（介質電離至電流導通）與極間電壓／電流門檻，把每個脈衝分為四種狀態（Abhilash et al.；EP2951111A1）：

- **開路（OS）**：Vg > VTOC 持續超過 td，Ig ≈ 0。間隙過大或伺服進給過慢。
- **正常火花（NS）**：td > 0，VTN < Vg < VTOC 且電流穩定，有效熱侵蝕。
- **異常電弧（AS）**：td 極短或近零，VTsc < Vg < VTN 且電流偏高，局部熱負荷劇增。
- **短路（SS）**：td ≈ 0、Vg < VTsc、電流失控，電極線與工件接觸或導電屑橋接。
- **失效門檻**：異常電弧＋短路脈衝占比超過總脈衝週期 80% 時，極高機率斷絲，Ra 惡化可達 70%。

聲發射（AE）互補價值與陷阱：

- 單靠電流／電壓分不出「有效移除材料」與「重複加熱熔渣的二次放電」；低導電度陶瓷／複合材料（如 TiC+Al2O3，SPIE 1186709）摩擦短路時電流上升、振動聲學 RMS 卻驟降。
- **斷絲前頻譜指標 Kf**（硬質合金 WC-TiC-Co）：潔淨介質以 10–20 kHz 高頻為主；排屑惡化逼近斷絲前，10–20 kHz 振幅驟降逾 5 倍、1–3 kHz 上升逾 2 倍，Kf = AE_10–20kHz / AE_1–3kHz 衰減達 12 倍。
- 現場雜訊：AE 貼在夾治具／工作台易混入沖水湍流、導絲嘴摩擦、幫浦脈動與夾具阻尼變化，實驗室 r = 0.99 難以直接移植。
- 高速攝影驗證（GFMS Cut P550）：電氣脈衝計數與光學放電誤差在 1.3% 內，斷絲前光學放電面積滑動均值攀升；單量電極線振動沒有可偵測的斷絲預警。

### 「物理約束」三個技術層級

評估論文或系統商方案時先追問屬於哪一層：

1. **輸出邊界與軟懲罰項**：損失函數加入工程上下界懲罰，只能排除負值或違反幾何下界（如 Kerf < d_wire + 2·gap）的預測，沒求解熱傳／電漿方程；下界設 TWR ≥ 0 時最佳化器仍可能貼邊輸出 TWR = 0.00%。
2. **混合殘差模型**：先以解析熱平衡／單脈衝能量模型算物理基準，ML 只學排屑擾動與非線性殘差。目前工業落地性價比最高。
3. **完整 PINN**：瞬態熱傳導方程直接寫入損失函數。放電邊界條件（沖水流場、熔渣濃度）難以精確給定，訓練與推論成本高，即時現場極罕見。

### 控制迴路延遲現實

| 時間尺度 | 事件 | < 20 ms 外部 HDT 定位 |
| :--- | :--- | :--- |
| 1–20 μs | 單一放電脈衝（ON 2–14 μs, OFF 10–16 μs） | 無法介入，須 CNC 內部 FPGA／專用 ASIC 逐脈衝防電弧 |
| 數百 μs | 斷絲前集中放電累積、斷絲瞬間殘餘電弧刮傷 | 來不及阻斷，原廠防斷絲也常留殘餘燒痕 |
| 10–200 ms | 熔渣堆積、連續電弧叢發、AE Kf 漂移、線熱軟化頸縮前兆 | HDT 甜蜜點：異常預警、進給倍率降速、沖水排屑恢復 |
| 數秒至數分鐘 | 濾紙阻塞、樹脂劣化、厚度切換、槽體熱漂移 | 邊緣 IPC 統計監控、品質漂移警示、參數建議 |

### 封閉 CNC 架構與域偏移

- **介面現況**：FANUC FOCAS（TCP 8193）可深讀狀態／異警／倍率／巨集變數，須開通乙太網選配；Mitsubishi 多以 MTConnect 唯讀監控；Sodick／Makino／GFMS 高度封閉，選配 OPC UA（umati）或 MTConnect。
- **核心硬傷**：標準協定不開放外部 AI 微秒級寫入放電參數（Ton、Toff、Ip、伺服增益）。高頻波形須外部 DAQ：高壓隔離差分探棒量 Vg、羅氏線圈／霍爾探棒量 Ig、夾具端 AE，並與 CNC 狀態旗標時間同步。
- **五大域偏移變數**：工件厚度／階梯面、電極線種類與線徑、去離子水電導率與耗材老化、上下噴嘴間距（避空階梯）、跨材質切換（D2／SKD11 → WC-Co 或 Inconel 718，再鑄層可達 1–50 μm）。

## 常用語法 / 範例程式

本文件無程式碼；關鍵公式如下：

```text
斷絲前頻譜指標：Kf = AE_10–20kHz / AE_1–3kHz   （衰減達 12 倍為排屑惡化先兆）
單脈衝能量：    Ed = ∫[0..T_on] Vg(t) · Ig(t) dt
軟懲罰損失：    L = L_MSE + λ_opt·L_opt
                  + λ_phys·Σ_k [max(0, ŷ_k − y_k,max) + max(0, y_k,min − ŷ_k)]
切縫幾何下界：  Kerf ≥ d_wire + 2 · gap
PINN 熱傳方程： ρ·cp·∂T/∂t = ∇·(k∇T) + q_Joule
```

## 參數與限制

| 參數 / 項目 | 說明 | 預設值 / 限制 |
| :--- | :--- | :--- |
| 異常脈衝占比 | 異常電弧＋短路占總脈衝週期 | > 80% 極高機率斷絲，Ra 惡化可達 70% |
| HDT 偵測延遲 | 摘要宣稱值 | < 20 ms；只能做 10–200 ms 尺度預警，不能逐脈衝控制 |
| AE 相關性 | AE RMS 對 Ra／MRR（36 組 D2 實驗） | r = 0.99／0.91，實驗室條件，現場雜訊下不可直接移植 |
| 模型精度 | RF LOOCV（D2 8 mm） | Ra R²=0.962、RMSE 0.124 μm；誤差與最佳化幅度同數量級 |
| 訓練域 | Bano et al. 模型厚度 | 8 mm，不可外推至不同厚度 |
| FANUC FOCAS | 乙太網讀取介面 | TCP Port 8193，須原廠選配；唯讀為主 |
| 外部寫入 | AI 改寫 Ton／Toff／Ip | 標準協定不開放，須原廠認可介面＋失效安全審查 |

## 常見錯誤與解法

- **黑箱模型給出違物理參數**：加物理邊界護欄（正值損耗下界、幾何切縫下界）與 OOD 不確定度警示，輸入落出訓練凸包自動降級人工確認。
- **把 < 20 ms 當即時控制**：逐脈衝防電弧只能靠 CNC 內部硬體；外部 HDT 定位在異常預警與進給降速聯鎖。
- **只用同批試片隨機切分驗證**：改做 Leave-One-Material-Out、Leave-One-Thickness-Out，跨至少 2 台機台與新舊濾芯狀態。
- **AE 現場雜訊污染**：沖水湍流、導絲嘴摩擦、幫浦脈動、夾具阻尼都要在影子模式期量化誤報率，不要直接套實驗室相關性。
- **DAQ 斷線誤判待機**：網路／DAQ 斷線必須標記缺失值（Missing），不可誤判機台待機（Idle）。
- **一步到位全閉迴路**：依四階段漸進，先唯讀與影子預警，跨班別前瞻驗證穩定且原廠介面通過失效安全審查後，才開放有上限的監督聯鎖。

### 四階段導入藍圖

1. **非侵入式同步擷取與事件標註（唯讀基建）**：外部隔離 Vg、Ig 與夾具端 AE（寬頻 RMS＋Kf），經 OPC UA／MTConnect／FOCAS 或 PLC I/O 對齊 CNC 狀態；建立異常標籤庫，記錄斷絲座標、轉角燒傷、樹脂更換、濾芯壓差、換絲批次。
2. **影子模式異常預警**：先用可解釋指標（異常電弧＋短路占比、AE Kf 漂移）在 10–200 ms 視窗預警，不干預加工，連續數週比對原廠斷絲／異警紀錄，量化誤報率與提前預警秒數。
3. **跨材質與跨板厚泛化壓測**：留一材質、留一厚度、跨機台與濾芯狀態；輸出掛物理護欄與 OOD 警示。
4. **人機協作建議 → 有限度監督聯鎖**：機邊看板給參數微調建議（降進給倍率、加 Toff、檢修噴嘴），技師確認執行並回收 Ra 與三次元數據；驗證穩定後才考慮有上限的自動降速／暫停聯鎖。

## 參考文獻

1. Lakkundi, A. R., & Kulkarni, V. N. (2026). Physics-Informed Hybrid Digital Twin for Real-Time Multi-Sensor Intelligence and Adaptive Control in Wire Electrical Discharge Machining. Applied Soft Computing, 198, 115267, DOI: 10.1016/j.asoc.2026.115267.
2. Koukha, M. A., et al. (2026). Artificial intelligence for modeling and optimization of electrical discharge machining: a critical review and cross-process synthesis. Int. J. Adv. Manuf. Technol., DOI: 10.1007/s00170-026-19575-4.
3. Bano, S., Younas, M., Asim, T., Kumari, P., & Mishra, P. (2026). An Intelligent Approach for Predicting Precision Machining of Wire EDM Process Using Machine Learning. J. Manuf. Mater. Process., 10(11), 505, DOI: 10.3390/jmmp10110505.
4. Grigoriev, S. N., et al. (2021). Wire EDM Monitoring Using Acoustic Emission Spectral Ratios. Metals, 11(11), 1865.
5. Abhilash, P. M., et al. Machine Learning Based Classification and Analysis of Wire-EDM Discharge Pulses (ResearchGate Pub. 370784902).
6. Fraunhofer IPT. High-Speed Optical Wire-Break Validation on GFMS Cut P550.
7. Industrial CNC Connectivity: FOCAS vs. MTConnect vs. OPC UA & EDM Monitoring (ThingConnect; Spall Guides).

## 原文數字對照補遺（2026-12-27 逐項稽核）

以下為對照 Gemini 原文後補齊的次要數字、日期與出處編號，確保原文數字不遺漏：

- **品質保證數位孿生回顧**：2026 年 10 月系統回顧橫跨 2017–2026 年共 235 篇文獻（Anindya, 2026，EAA 架構，ResearchGate Pub. 404203977），結論為尚無已審查研究建立完全通過可靠性驗證的端到端全自動干預閉迴路。
- **文獻日期**：Bano et al. 為 2026 年 11 月 JMMP 開放取用研究（10(11), 505）；Koukha et al. 為 2026 年 11 月；Lakkundi & Kulkarni 為 Applied Soft Computing Vol. 198, Article 115267 (2026)。
- **AE 頻譜出處**：Grigoriev et al., Metals 2021，硬質合金 WC-TiC-Co，監測 1–3 kHz 與 10–20 kHz 兩組八度音程頻帶。
- **脈衝分類出處**：Abhilash et al.；EP2951111A1。異常電弧＋短路占比 > 80% 與 Ra 惡化 70% 引 Abhilash et al.。
- **陶瓷複合材料例**：TiC+Al2O3，SPIE 1186709。
- **高速攝影驗證**：Fraunhofer 於 GFMS Cut P550，電氣脈衝計數與光學放電誤差 1.3% 以內。
- **CNC 介面出處**：FANUC FOCAS 預設 TCP Port 8193（ThingConnect）；Mitsubishi MTConnect（Spall Guides）；Sodick／Makino／GFMS OPC UA（umati / OPC 40501）或 MTConnect（ThingConnect）。
- **原文結構**：全文共 7 節、7 項參考文獻；時間尺度對照表與三大文獻盤點表為主要表格。
