---
url: /mod/qywx.md
---
# x qywx

使用 x qywx 發送、監聽企業微信消息。


::: tip 羣機器人（x qywx bot）
可用於向羣聊發送單向通知，例如，CI/CD 構建通知（GitHub Actions），服務器監控告警

獲取方式: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip 智能機器人（x qywx abot）
用於發送和接收消息，通過 WebSocket 啓動後台監聽消息服務

首次使用需要配置 bot_id 和 bot_secret（從企業微信開放平台創建應用獲取）

配置命令：x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip 接入 x claw 作為私人 AI 助手：
1. 配置 bot_id 和 bot_secret
2. 啓動企業微信後台監聽消息服務：x qywx abot service start
3. 啓動 x claw 接入企業微信: x claw start --qywx
:::


## Examples

交互模式初始化配置

```sh
x qywx init
```

發送文本消息到企業微信羣

```sh
x qywx send --text "x-cmd 新版本發佈成功"
```

使用智能機器人發送文本消息

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

啓動智能機器人監聽服務

```sh
x qywx abot service start
```

停止監聽服務

```sh
x qywx abot service stop
```

啓動交互式指令模式，將收到的消息作為命令執行並返回結果

```sh
x qywx react --runner repl
```

## Usage

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | 企業微信配置管理 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | 當前會話默認值管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x qywx send](/mod/qywx/send.md) | 使用企業微信羣機器人發送消息（等同於 x qywx bot send） |
| [x qywx bot](/mod/qywx/bot.md) | 使用企業微信羣機器人發送消息 |
| [x qywx abot](/mod/qywx/abot.md) | 使用企業微信智能機器人發送消息和管理監聽服務 |
| [x qywx react](/mod/qywx/react.md) | 監聽企業微信消息，根據指定模式自動回覆消息 |
| [x qywx listen](/mod/qywx/listen.md) | 監聽企業微信消息（WebSocket 長連接） |
| [x qywx init](/mod/qywx/init.md) | 使用交互模式初始化配置 |
