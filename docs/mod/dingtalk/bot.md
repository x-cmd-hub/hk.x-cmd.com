---
url: /mod/dingtalk/bot.md
---
# x dingtalk bot

使用釘釘羣機器人發送消息

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | 使用釘釘羣機器人發送消息 |


### x dingtalk bot send

使用釘釘羣機器人發送消息


- **Examples**:

發送文本消息到釘釘羣

```sh
x dingtalk bot send --text "x-cmd 新版本發佈成功"
```

發送 markdown 消息到釘釘羣

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本發佈成功\n v1.0.0"
```

發送一個標題為 "Demo of Dingtalk"，鏈接到 "https://x-cmd.com/mod/dingtalk" 的富文本消息

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **Usage**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--raw` |  | 發送原始的 JSON 數據 |
| `--text` |  | 發送文本消息 |
| `--markdown` |  | 發送 markdown 消息 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--link` | 發送鏈接消息 |
| `--richtext` | 發送富文本消息 |
| `--sing_action` | 發送整體跳轉 ActionCard 消息 |
| `--multi_action` | 發送獨立跳轉 ActionCard 消息 |
