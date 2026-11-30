---
url: /mod/claw/cookbook-5.md
---

# Telegram 接入 AI Agent

`x telegram` 提供 Telegram 機器人接入能力。搭配 `x claw` 使用，登錄後啓動機器人服務，即可在 Telegram 中與 AI Agent 交互。

## 創建 Telegram 機器人

1. 添加 [BotFather](https://t.me/botfather) channel

2. 發送 /newbot 指令，按提示設置機器人名稱和用户名（必須以bot結尾）。
- 創建成功後，BotFather 會提供一串API Token，複製並保存好。

![BotFather](/image/mod/openclaw.5_1.webp)

## 初始化配置

配置 token：

```bash
x telegram init
```

## 啓動 Claw

接下來啓動 Claw 服務：

```bash
x claw start
```

## 開始使用

在 Telegram 中向機器人發送消息，`x claw` 自動接收並調用 Claude Code 處理後回覆。
