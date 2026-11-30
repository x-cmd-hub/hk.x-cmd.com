---
url: /mod/dingtalk.md
---
# x dingtalk

使用 x dingtalk 向你的釘釘羣發送消息。首次使用需要配置 webhook url。


::: tip 釘釘羣機器人 webhook url 獲取指引: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- 交互環境中可使用 `x dingtalk init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x dingtalk --cfg webhook=<webhook_url>` 添加 webhook url
:::


## Examples

設置 webhook url

```sh
x dingtalk --cfg webhook=<webhook>
```

發送文本消息到釘釘羣

```sh
x dingtalk send --text "x-cmd 新版本發佈成功"
```

發送 markdown 消息到釘釘羣

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本發佈成功\n v1.0.0"
```

發送一個標題為 "Demo of Dingtalk"，鏈接到 "https://x-cmd.com/mod/dingtalk" 的富文本消息

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## Usage

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | 釘釘配置管理 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | 當前會話默認值管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dingtalk send](/mod/dingtalk/send.md) | 使用釘釘羣機器人發送消息（等同於 x dingtalk bot send） |
| [x dingtalk bot](/mod/dingtalk/bot.md) | 使用釘釘羣機器人發送消息 |
| [x dingtalk init](/mod/dingtalk/init.md) | 使用交互模式初始化配置 |
