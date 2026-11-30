---
url: /mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

把你的 AI（Claude、Kimi、Codex 等）接入微信、企業微信、飛書、Telegram。

在羣裏 @機器人即可對話，AI 會自主查資料、寫代碼、處理數據，並把結果發回羣裏。

直接輸入 x claw 即可和 AI 管理員對話，管理所有平台、查看聊天記錄、設置定時任務。


::: tip 直接輸入 x claw，和 AI 管理員對話，管理所有 IM 平台、查看聊天記錄、設置定時任務。
x claw start 啓動後台服務，然後通過 x claw connect &lt;im&gt; 連接具體平台。

x claw 'msg' 單條處理，不用進交互模式也能快速查詢或執行一次性任務。
:::


## Examples

示例: 直接和 AI 管理者對話

```sh
x claw
```

示例: 啓動 claw 後台服務

```sh
x claw start
```

示例: 啓動服務後連接微信

```sh
x claw connect weixin
```

示例: 單條查詢聊天記錄，快速獲取摘要

```sh
x claw '今天飛書羣有什麼重要消息'
```

示例: 一句話總結討論並提取 action items

```sh
x claw '總結一下飛書羣今天的討論，把待辦事項列出來'
```

示例: 啓動服務並連接飛書所有羣聊

```sh
x claw start && x claw connect feishu:groups
```

示例: 查看服務、IM 連接和定時任務狀態

```sh
x claw status
```

示例: 查看 claw 服務實時日誌

```sh
x claw log
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw start](/mod/claw/start.md) | 啓動 x claw 後台服務 |
| [x claw stop](/mod/claw/stop.md) | 停止 x claw 後台服務，機器人停止接收和回覆消息 |
| [x claw restart](/mod/claw/restart.md) | 重啓 x claw 後台服務，重新連接 IM 平台 |
| [x claw service](/mod/claw/service.md) | 管理 x claw 後台服務 |
| [x claw status](/mod/claw/status.md) | 查看網關服務狀態 |
| [x claw log](/mod/claw/log.md) | 查看網關服務日誌（按時間線排序） |
| [x claw connect](/mod/claw/connect.md) | 連接指定 IM 平台及會話，激活消息監聽通道。支持同時連接多個平台。 |
| [x claw disconnect](/mod/claw/disconnect.md) | 斷開指定 IM 平台及會話的連接，停止對應的消息監聽。支持同時斷開多個平台。 |
| [x claw agentrequest](/mod/claw/agentrequest.md) | 向 AI Agent 發送消息請求，觸發 Agent 執行指定任務並將結果回覆到對應 IM 會話。 |
| [x claw weixin](/mod/claw/weixin.md) | 微信消息查詢工具 |
| [x claw telegram](/mod/claw/telegram.md) | Telegram 消息查詢工具 |
| [x claw feishu](/mod/claw/feishu.md) | 飛書消息查詢工具 |
| [x claw cron](/mod/claw/cron.md) | 定時任務管理（封裝 x cron） |
| [x claw harness](/mod/claw/harness.md) | 查看或切換 claw 使用的默認 agent harness（如 claude、codex、kimi-cli 等）。 |
| [x claw manager](/mod/claw/manager.md) | x claw 的默認子命令。與 claw 核心管理者對話，管理 IM 平台、聊天記錄和定時任務。 |
| [x claw workspace](/mod/claw/workspace.md) | 手動檢查並更新 workspace 模板 |
| [x claw init](/mod/claw/init.md) | 初始化 claw 所需的 AI Agent 配置（內部執行 x agent init） |
| [x claw qywx](/mod/claw/qywx.md) | 企業微信消息查詢工具 |
