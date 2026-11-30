---
url: /mod/claw/cookbook-1.md
---

# 把 Claude Code 裝進你的微信，隨時差遣 AI 幫你幹活

相比 OpenClaw，`x claw` 有三個顯著優勢：

- **輕量高效**：用 bash 實現，體積小，無需額外依賴，服務器和容器環境都能快速部署
- **安全可靠**：不暴露任何網絡端口，無需配置防火牆，從源頭杜絕安全風險
- **無風險使用 Claude/Codex 官方訂閲套餐**：能讓你安全使用 Claude Code、Gemini CLI、Codex 等官方訂閲套餐，不會導致封號

## 快速上手

### 第一步：接入微信

```bash
x weixin login
```

![weixin](/image/mod/claw.1_2.webp)

運行後彈出二維碼，用微信掃碼接入。

### 第二步：啓動 Claw

```bash
x claw start
```

### 第三步：開始使用

在微信中發送消息給 Claude Code，`x claw` 自動接收、處理並回復。

![run](/image/mod/claw.1_3.webp)

## 常見問題（FAQ）

### Q: 如果服務意外中斷怎麼辦？

`x claw` 內置自動重連機制，服務恢復後會繼續接收遺漏的消息，不會丟失任何對話內容。

### Q: 如何查看 AI 的工作記錄？

`x claw` 將每次對話和工作成果以 Markdown 格式保存在了本地工作區的 `memory/` 目錄中，你可隨時回溯查看歷史記錄。

### Q: 使用 Claude Code 等官方訂閲套餐會不會被封號？

不會。`x claw` 通過調用本地已安裝的 Claude Code、Gemini CLI、Codex 等官方命令來執行任務，屬於這些官方工具的正常使用場景，不違反訂閲協議。

### Q: 如何配置 Claude Code 使用其他模型？

如果你想讓 Claude Code 使用 **DeepSeek V4** 等其他模型，請[參考相應接入文檔](/mod/claude/cookbook-5.md)。

### Q: 如何切換 Codex、Kimi CLI 作為 Agent 引擎？

運行交互式配置命令：

```bash
x agent init
```

按照指引選擇目標引擎，即可完成切換。
