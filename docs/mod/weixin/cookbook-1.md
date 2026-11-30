---
url: /mod/weixin/cookbook-1.md
---

# x weixin - 接入微信 ClawBot 機器人

作為一個開發者，最消磨意志的時刻，不是修 Bug，而是等。

等 Agent 跑完任務，等一個幾百 GB 的資料庫遷移，等一個極其緩慢的編譯打包。時不時就要看一眼，生怕進程在中途某個節點報錯斷掉。
如果你還同時開着好幾個實驗，最痛苦的就是在十幾個 Tab 之間來回切換檢查進度。

`x weixin` 專為 Agent 和 自動化流程設計，讓你的 Agent、自動化操作在任務結束時，把執行報告、生成的圖表、甚至是異常截圖，直接推送到你的手機微信。

![x weixin send](/image/mod/weixin_send.1.webp)

## 典型場景

當你的 Claude Code、Codex 等 Agent 跑完任務時，直接發個微信通知自己，再也不用盯着屏幕。

```bash
# 任務執行成功後通知
x weixin send --text "✅ 任務已完成"
```

集成到 CI/CD 流水線，代碼部署、測試結果實時推送，團隊協作更高效。

```bash
# 部署成功後通知
x weixin send --text "🚀 項目已部署成功，版本：v1.2.3"
```

## 初始化配置

在使用 `x weixin` 之前，需要先完成機器人賬號的授權。
運行以下命令，使用微信掃描彈出的二維碼即可。

```sh
x weixin login
```

登錄成功後，憑證會自動保存到本地，後續使用無需重複登錄。

![x weixin login](/image/mod/weixin_login.webp)

## 發送多媒體消息

除了文本消息外，`x weixin` 還支持發送圖片、文件、視頻。

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## 消息監聽：實現自動化交互

`x weixin` 還實現了消息監聽功能。通過長輪詢方式，你可以實時獲取發送給微信機器人的消息，從而實現各種自動化交互。

```sh
x weixin listen poll
```

當你啓動消息監聽後，機器人會持續監聽收到的消息。你可以根據接收到的消息內容，編寫腳本實現自動回覆、觸發其他操作等功能。

![x weixin send](/image/mod/weixin_send.2.webp)

## 更多探索

`x weixin` 還提供了其他實用功能：

::::ul
:::li 配置管理 (`--cfg`)
管理機器人的配置信息，包括 token、默認參數等
:::

:::li Profile 管理 (`--cur`)
為不同的使用場景創建獨立的配置Profile
:::

:::li 快捷發送 (`send`)
`x weixin send` 是 `x weixin bot send` 的簡寫形式
:::
::::
