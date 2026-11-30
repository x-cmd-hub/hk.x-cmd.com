---
url: /mod/discord.md
---
# x discord

使用 x discord 向你的 Discord 羣發送消息。首次使用需要配置 webhook url。


::: tip Discord 羣機器人 webhook url 獲取指引: https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- 交互環境中可使用 `x discord init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x discord --cfg webhook=<webhook_url>` 添加 webhook url
:::


## Examples

發送文本類型的消息到你的 discord

```sh
x discord send <content>
```

## Usage

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | Discord 配置管理 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | 當前會話默認值管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x discord send](/mod/discord/send.md) | 發送消息 |
| [x discord bot](/mod/discord/bot.md) | 發送消息 |
| [x discord init](/mod/discord/init.md) | 使用交互模式初始化配置 |
