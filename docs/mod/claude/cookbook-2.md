---
url: /mod/claude/cookbook-2.md
---

# Claude Code 接入智譜 GLM-5 模型教程 - x claude zhipu 配置指南

## 🤔 為什麼選擇 `x claude zhipu`？

1.  **⚡ 簡化配置**：告別繁瑣配置，不再需要翻看 Claude Code 文檔研究如何修改環境變量或 Base URL。
2.  **🤝 雙劍合璧**：既保留了 Claude Code 優秀的任務編排和終端執行能力，又享受到了智譜 AI 在代碼生成、bug 修復上的專業水準。
3.  **⚡ 快速配置**：整個適配過程不到 5 秒。

## 🚀 快速上手

你不需要配置複雜的代理，也不需要手動編輯 `config` 文件，只需要以下幾步：

### 1️⃣ 配置智譜 AI API Key

在獲取[智譜 AI API Key](https://open.bigmodel.cn/usercenter/proj-mgmt/apikeys) 之後，無需手動修改複雜的配置文件，直接使用 `x-cmd` 的交互式命令即可完成環境初始化。

```bash
# 配置 zhipu API key
x zhipu init
```

- **交互式配置**：系統會提示你輸入剛才獲取的 API Key 以及設置使用的 AI 模型（如 glm-5）。

- **自動保存**：x-cmd 會自動將密鑰安全地配置到全局環境變量中，供後續的 `x claude` 和 zhipu 相關模組調用。

### 2️⃣ 一行命令開啓新世界

在終端直接輸入：

```bash
x claude zhipu
```

一旦設置完成，它會自動為你完成所有的適配工作（包括依賴安裝與環境配置），並直接喚起你熟悉的 Claude Code 界面。

### 3️⃣ 開始 Coding！

現在，你可以像平常一樣對它下令：
*   "幫我重構這個 Python 函數，提高代碼可讀性。"
*   "分析這段 JavaScript 代碼的時間複雜度。"
*   "根據這個需求文檔，生成對應的資料庫表結構。"

你會發現，它不僅理解能力強，而且在處理複雜邏輯時思路清晰，代碼質量高。

## ❓ 常見問題 (FAQ)

### ❌ Q1：使用 x claude zhipu 會影響 Claude Code 原有的功能嗎？

不會。`x claude zhipu` 的本質是更換了底層的推理引擎（Model Backend）。Claude Code 強大的 Agent 能力（如讀取文件、執行測試命令、搜索代碼）依然保留，只是它現在聽從的是智譜 AI 的指令調度。

### 🔑 Q2：我需要每次使用都輸入 API Key 嗎？

不需要。`x-cmd` 會安全地管理你的配置。第一次配置完成後，後續只需輸入 `x claude zhipu` 即可直接進入工作狀態。

### 💪 Q3：智譜 AI 的模型在處理代碼時真的夠強嗎？

`x claude zhipu` 接入的是智譜 AI **最新發布的 GLM-5 模型**，該版本在代碼理解、生成和調試方面進行了全面優化。

