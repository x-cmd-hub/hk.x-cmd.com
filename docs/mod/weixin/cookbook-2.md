---
url: /mod/weixin/cookbook-2.md
---

# 微信接入 AI Agent

`x weixin` 提供微信機器人接入能力。登錄後啓動機器人服務，再通過 `x claw` 即可在微信中與 AI Agent 交互。

## 登錄微信機器人

首先登錄微信機器人賬號：

```bash
x weixin login
```

![x weixin login](/image/mod/weixin_login.webp)

登錄成功後，憑證會自動保存到本地，後續使用無需重複登錄。

## 啓動服務

運行以下命令啓動微信機器人服務：

```bash
x weixin bot service start
```

服務在後台運行。

## 啓動 Claw

接下來啓動 Claw 服務：

```bash
x claw start
```

## 開始使用

在微信中向 **微信ClawBot** 發送消息，`x claw` 自動接收並調用 Claude Code 處理後回覆。

![run](/image/mod/claw.1_3.webp)
