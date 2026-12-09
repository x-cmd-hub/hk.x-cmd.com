---
url: /mod/claw/cookbook-4.md
---

# 企業微信接入 AI Agent

`x qywx` 提供企業微信機器人的接入能力。搭配 `x claw`，你可以直接在企業微信中與 AI Agent 交互。

## 創建企業微信機器人

1. 在 WxWork 客户端中，點擊「工作台」-「智能機器人」，然後「創建機器人」-「手動創建」，選擇 API 模式創建

![創建機器人](/image/mod/openclaw.8_1.webp)
![選擇 API 模式創建](/image/mod/openclaw.8_2.webp)

2. 選擇以「長連接」方式創建，獲取 **Bot ID** 和 **Secret**，保存備用

![選擇長連接並獲取憑證](/image/mod/openclaw.8_3.webp)

## 初始配置

配置憑證：

```bash
x qywx init
```

## 啓動服務

```bash
x qywx abot service start
```

服務在後台運行。

## 啓動 Claw

```bash
x claw start
```

## 開始使用

在企業微信中向機器人發送消息。`x claw` 自動接收、處理，並通過 Claude Code 回覆。
