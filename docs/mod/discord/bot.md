---
url: /mod/discord/bot.md
---
# x discord bot

發送消息

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x discord bot send](#x-discord-bot-send) | 發送消息 |


### x discord bot send

發送消息


- **Examples**:

發送文本類型的消息到你的 discord

```sh
x discord bot send <content>
```

上傳本地文件到你的 discord

```sh
x discord bot send file <file_path>
```

- **Usage**:

```sh
x discord bot send [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--raw` |  |
| `--text` | 發送文本類型的消息 |
| `--file` | 上傳本地文件 |
| `--card` | 發送卡片類型的消息 |
