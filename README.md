# dev-ref-notes

個人開發參考筆記庫，存放 API / SDK 使用方式、語法筆記與常見錯誤解法，供自己與 AI 助手（例如透過 GitHub MCP 連接的 Copilot）查閱。

## 如何使用

1. 先看 [`INDEX.md`](INDEX.md)，依關鍵字與內容摘要找到目標文件。
2. 再讀取 `docs/` 底下對應的完整文件。

## 新增文件

1. 複製 [`docs/_template.md`](docs/_template.md) 為新文件，依格式填寫。
2. 在 [`INDEX.md`](INDEX.md) 的表格新增一列：檔案路徑、分類、關鍵字、內容摘要、更新日期。

## 目錄結構

```text
dev-ref-notes/
├── README.md           # 簡短說明（給人看）
├── INDEX.md            # 總目錄（給 Copilot MCP 查檔案用）
└── docs/
    ├── _template.md    # 新增文件時的複製範本
    └── example-api.md  # 實際存放的參考文件
```

## 注意

這是公開 repo，不要放入 API key、密碼、token 或其他敏感資訊。
