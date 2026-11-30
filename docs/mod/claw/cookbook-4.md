---
url: /mod/claw/cookbook-4.md
---

# 企業微信接入 AI Agent

`x qywx` 提供企業微信機器人接入能力。搭配 `x claw` 使用，登錄後啓動機器人服務，即可在企業微信中與 AI Agent 交互。

## 創建企業微信智能機器人

1. 在企業微信客户端中，點擊「工作台」-「智能機器人」，然後「創建機器人」-「手動創建」，選擇 API 模式創建

![創建機器人](/image/mod/openclaw.8_1.webp)
![選擇 API 模式創建](/image/mod/openclaw.8_2.webp)

2. 選擇以「長連接」方式創建，獲取 **Bot ID** 和 **Secret**，記錄備用

![選擇長連接並獲取憑證](/image/mod/openclaw.8_3.webp)

## 初始化配置

配置 webhook：

```bash
x qywx init
```

## 啓動 Claw

接下來啓動 Claw 服務：

```bash
x claw start
```

## 開始使用

在企業微信中向機器人發送消息，`x claw` 自動接收並調用 Claude Code 處理後回覆。

