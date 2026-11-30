---
url: /mod/telegram.md
---
# x telegram

使用 x telegram 向你的 Telegram 羣或頻道發送消息。首次使用需要配置羣機器人的 token。


::: tip 羣機器人（x telegram bot）
用於向羣聊或頻道發送單向通知，例如 CI/CD 構建通知、服務器監控告警

首次使用需要配置 bot token

配置命令：x telegram --cfg token=&lt;token&gt;

Token 獲取指引: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip 接入 x claw 作為私人 AI 助手：
1. 配置 bot token
2. 啓動 Telegram 網關服務：x telegram bot service start
3. 啓動 x claw 接入 Telegram: x claw start --telegram
:::


## Examples

交互模式初始化配置

```sh
x telegram init
```

設置羣機器人的 token

```sh
x telegram --cfg token=<token>
```

發送文本消息到 Telegram 羣

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

發送文本消息到 Telegram 頻道

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

發送 a.png 圖片到 Telegram 羣

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

啓動 Telegram 網關服務

```sh
x telegram bot service start
```

查看網關服務狀態

```sh
x telegram bot service status
```

查看網關服務日誌

```sh
x telegram bot service log
```

停止網關服務

```sh
x telegram bot service stop
```

## Usage

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | telegram 配置管理 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | 當前會話默認值管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x telegram send](/mod/telegram/send.md) | 使用 Telegram 羣機器人發送消息（等同於 x telegram bot send） |
| [x telegram bot](/mod/telegram/bot.md) | 使用 Telegram 羣機器人發送消息 |
| [x telegram listen](/mod/telegram/listen.md) | 長輪詢監聽 Telegram 消息 |
| [x telegram parse](/mod/telegram/parse.md) | 解析 Telegram 消息數據，自動下載媒體文件 |
| [x telegram init](/mod/telegram/init.md) | 使用交互模式初始化配置 |
| [x telegram react](/mod/telegram/react.md) | 監聽 Telegram 消息，根據指定模式自動回覆消息 |
