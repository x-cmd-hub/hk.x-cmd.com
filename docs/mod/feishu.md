---
url: /mod/feishu.md
---
# x feishu

使用 x feishu 發送、監聽飛書消息。


::: tip 羣機器人（x feishu bot）
可用於向羣聊發送單向通知，例如，CI/CD 構建通知（GitHub Actions），服務器監控告警

獲取方式: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip 智能機器人（x feishu abot）
用於發送和接收消息，通過指定模型啓動後台監聽消息服務，例如，接入 x claw 作為私人 AI 助手

首次使用需要配置 app_id 和 app_secret（從飛書開放平台創建應用獲取）

配置命令：x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

創建指引: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip 消息監聽服務有兩種模式（x feishu abot service）：
1. --admin — 單聊模式（默認）

    監聽機器人創建者與機器人之間的消息，作為私人 AI 助手

    首次啓動需要配置 owner chat_id

    配置命令：x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — 羣聊模式

    不指定 chat_id：自動獲取所有羣列表並監聽每個羣

    指定 chat_id：監聽指定羣
:::

::: tip
chat_id 獲取方式：聊天頁面 -&gt; 右上角設置 -&gt; 底部獲取
:::

::: tip 接入 x claw 作為私人 AI 助手：
1. 配置 app_id 、app_secret 和 owner chat_id
2. 啓動飛書後台監聽消息服務：x feishu abot service start
3. 啓動 x claw 接入飛書: x claw start --feishu
:::


## Examples

交互模式初始化配置

```sh
x feishu init
```

發送文本消息到飛書羣

```sh
x feishu send --text "x-cmd 新版本發佈成功"
```

使用智能機器人發送文本消息

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

啓動智能機器人監聽服務（單聊模式）

```sh
x feishu abot service start
```

以羣聊模式啓動，監聽所有羣

```sh
x feishu abot service start --group
```

以羣聊模式啓動，監聽指定羣的消息

```sh
x feishu abot service start --group <chat_id>
```

停止監聽服務（單聊模式）

```sh
x feishu abot service stop
```

停止羣聊模式監聽服務

```sh
x feishu abot service stop --group
```

重啓監聽服務（單聊模式）

```sh
x feishu abot service restart
```

查看監聽服務狀態（單聊模式）

```sh
x feishu abot service status
```

查看指定會話的服務日誌

```sh
x feishu abot service log <chat_id>
```

啓動交互式指令模式，將收到的消息作為命令執行並返回結果

```sh
x feishu react --runner repl
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu send](/mod/feishu/send.md) | 使用飛書羣機器人（webhook）發送消息（等同於 x feishu bot send） |
| [x feishu bot](/mod/feishu/bot.md) | 使用飛書羣機器人（webhook）發送消息 |
| [x feishu abot](/mod/feishu/abot.md) | 使用飛書智能機器人發送消息和管理監聽服務 |
| [x feishu listen](/mod/feishu/listen.md) | 長輪詢監聽飛書消息 |
| [x feishu group](/mod/feishu/group.md) | 獲取飛書羣組列表、羣信息、羣成員 |
| [x feishu parse](/mod/feishu/parse.md) | 解析飛書消息數據，自動下載媒體文件 |
| [x feishu react](/mod/feishu/react.md) | 監聽飛書消息，根據指定模式自動回覆消息 |
| [x feishu init](/mod/feishu/init.md) | 使用交互模式初始化配置 |
| [x feishu login](/mod/feishu/login.md) | 掃描二維碼登錄創建飛書機器人 |
| [x feishu --cur](/mod/feishu/--cur.md) | 當前會話默認值管理 |
| [x feishu --cfg](/mod/feishu/--cfg.md) | 飛書配置管理 |
