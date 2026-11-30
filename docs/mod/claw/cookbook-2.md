---
url: /mod/claw/cookbook-2.md
---

# 飛書接入 AI Agent

在給飛書接入 AI 時，很多開發者會遇到一個問題：使用現成的方案（比如 openclaw）往往需要綁定它們自帶的 Agent 引擎來處理消息。
但如果你的工作流已經重度依賴 Claude Code、Cursor 或 Codex 等本地引擎，這種強制綁定反而成了限制。

**`x-cmd`** 的 `x claw` + `x feishu` 這套組合正好對症下藥：飛書消息怎麼接、交給 Claude / Codex / Kimi / Gemini 中哪個 AI 引擎處理 —— **全由你説了算**。

## 接入飛書單聊

以下步驟將 AI Agent 接入飛書單聊，讓 Agent 成為你的私人 AI 助手 —— 在飛書中直接與它私聊對話，隨時差遣它幫你幹活。

### 第一步：登錄飛書並配置機器人

運行以下命令，掃描二維碼登錄飛書：

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

用飛書 App 掃碼後會提示你選擇：

- 選擇已有機器人：如果你之前創建過飛書機器人，可以直接選擇使用
- 創建新機器人：首次使用選擇此項，自動創建一個飛書機器人

登錄成功後，自動保存機器人憑證（app_id 和 app_secret），並給你發送一條消息，以此來獲得單聊的 chat id（啓動單聊監聽服務需要此 id）

### 第二步：配置 AI Agent

運行交互式配置命令，選擇你要使用的 Agent 工具：

```bash
x agent init
```

- 已有配置： 如果你此前已配置過 Claude Code 或 Codex，直接在列表中選擇即可。
- 首次配置： 如果是首次使用，以“Claude Code + Minimax”為例，只需在 x-cmd 啓動的 TUI 界面中選擇 claude-minimax，輸入你的 API Key 並回車，即可快速配置。

### 第三步：連接飛書

完成上述配置後，通過以下命令啓動 `claw` 服務，將飛書消息流與你選定的 AI Agent 橋接：

```bash
x claw start --feishu
```

連接成功後，你就可以直接在飛書私聊窗口中與它對話，讓它成為處理你日常任務的私人助手。

## 常見問題

### Q: 為什麼有時候 AI 回覆消息很慢？

這是因為 x feishu 引入了自適應輪詢（Adaptive Polling）機制。為了防止頻繁請求導致飛書 API 調用限制，並優化資源消耗，x feishu 會根據每個羣的最近消息活躍度，動態調整拉取消息的間隔時間：

| 羣活躍度 | 時間條件 | 輪詢間隔 |
|----------|----------|----------|
| 活躍 | 1 分鐘內有消息 | 2 秒 |
| 一般 | 5 分鐘內有消息 | 10 秒 |
| 冷羣 | 5 分鐘以上沒消息 | 30 秒 |
