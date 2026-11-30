---
url: /mod/claude/cookbook-9.md
---

# Claude Code 自動配置 MCP 服務器和 Skill 包 - x claude create 完整指南

## ✨ 核心功能：一站式環境搭建

`x claude cr` 會自動為你配置以下核心組件：

- 🔌 **MCP 服務器**：自動安裝和配置最實用的 Model Context Protocol 服務器。
- 🎯 **技能包系統**：預裝前端設計、技能創建等實用技能包，擴展 Claude 的專業能力。
- 🛠️ **開發工具鏈**：集成 Chrome DevTools、代碼分析工具等，打造完整的開發生態。

## 🚀 快速開始

### 1️⃣ 基礎環境：一鍵就緒

在項目根目錄運行以下命令，快速搭建標準開發環境：

```bash
x claude cr
```

這會自動配置：
- 🐙 **GitHub MCP**：直接在對話中讀取 GitHub 倉庫代碼、創建 PR、管理 Issue。
- 🧠 **Memory MCP**：賦予 Claude 長久記憶，記住你的項目規範和偏好。
- 💭 **Sequential-thinking MCP**：開啓“深度思考”模式，讓 AI 處理複雜邏輯時步驟更嚴謹。
- 📁 **Filesystem MCP**：提供更安全、符合規範的本地文件操作能力。
- 🎨 **技能包 (Skill Packs)**：預裝前端設計與技能創建工具，讓 AI 更懂業務。

### 2️⃣ 進階模式：按需定製

如果你是全棧開發者，或者需要特定的工具鏈，我們還支持更靈活的配置：

*   **想要瀏覽器控制能力？** (抓取網頁、UI 測試)
    ```bash
    x claude cr --chrome
    ```
*   **需要深度代碼分析？** (使用 Serena 引擎進行重構建議)
    ```bash
    x claude cr --serena
    ```
*   **成年人全都要？** (安裝所有可用工具，構建完整配置)
    ```bash
    x claude cr --all
    ```

## ❓ 常見問題 (FAQ)

### Q1：如果我已經配置過 Claude Code，運行這個會把我的配置覆蓋嗎？

**放心，不會。** `x claude cr` 採用增量配置策略。它會智能檢測現有的 MCP 服務器和工具，**只安裝缺失的部分**。你原有的自定義配置會得到保留。

### Q2：安裝過程中報錯了怎麼辦？

通常是因為缺少基礎依賴（如 `npm` 或 `python`）。`x claude cr` 會嘗試自動修復，但如果失敗，請檢查你的網絡連接或權限。你也可以通過 `x claude doctor` (如果有此功能) 或查看日誌來診斷問題。

### Q3：如何移除這些配置？

`x claude cr` 專注於“安裝”。如果你想移除某個 MCP 服務器，可以 claude cod 的 MCP 管理命令：

```bash
x claude mcp remove <server-name>
```

或者手動編輯配置文件進行清理。

### Q4：Sequential-thinking (順序思考) 是什麼？有什麼用？

這是一個強的 MCP 工具。它強制 Claude 在輸出代碼前，先在一個隱藏的塊中進行結構化的邏輯推演。**對於複雜的重構任務或算法問題，開啓這個功能可以顯著降低 AI 的幻覺率，提高代碼準確性。**
