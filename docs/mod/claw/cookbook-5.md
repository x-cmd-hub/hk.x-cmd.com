---
url: /mod/claw/cookbook-5.md
---

# Telegram 接入 AI Agent

`x telegram` 提供 Telegram 機器人的接入能力。搭配 `x claw`，你可以直接在 Telegram 中與 AI Agent 交互。

## 創建 Telegram 機器人

1. 添加 [BotFather](https://t.me/botfather) channel

2. 發送 /newbot 指令，按提示設置機器人名稱和用户名（必須以 "bot" 結尾）。
- 創建成功後，BotFather 會提供一串 API Token，複製並保存好。

![BotFather](/image/mod/openclaw.5_1.webp)

## 初始配置

配置 token：

```bash
x telegram init
```

## 啓動服務

```bash
x telegram bot service start
```

服務在後台運行。

## 啓動 Claw

```bash
x claw start
```

## 開始使用

在 Telegram 中向機器人發送消息。`x claw` 自動接收、處理，並通過 Claude Code 回覆。
