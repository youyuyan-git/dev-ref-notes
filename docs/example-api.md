# Example API 使用筆記

- **來源**：<原始官方文件或文章網址>
- **適用版本**：<例：v2.4+ / 2026-12>
- **用途**：示範參考文件的寫法，記錄某套件的初始化設定、常用參數與錯誤碼對照；實際使用時請替換為真實套件內容。

## 核心概念 / 規格重點

- 使用前需先初始化（init），再呼叫功能 API。
- 錯誤以錯誤碼回傳，處理方式見下方對照。

## 常用語法 / 範例程式

```python
# 最小可行範例（Minimal Example）
from example_sdk import ExampleClient

client = ExampleClient(param_a=True)
result = client.run()
print(result)
```

## 參數與限制

| 參數 / 項目 | 說明 | 預設值 / 限制 |
| :--- | :--- | :--- |
| `param_a` | 說明內容 | `true` |

## 常見錯誤與解法

- **錯誤訊息 A**：原因與處理方式
- **錯誤訊息 B**：原因與處理方式
