---
url: /mod/telegram/listen.md
---
# x telegram listen

長輪詢監聽 Telegram 消息

## Examples

啓動長輪詢監聽 Telegram 消息

```sh
x telegram listen
```

啓動監聽並保存消息到數據文件

```sh
x telegram listen --fp
```

以 JSON 格式輸出消息

```sh
x telegram listen --json
```

## Usage

```sh
x telegram listen [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | 將接收到的消息保存到數據文件 |
| `--json` | 以 JSON 格式輸出消息 |
| `--timeout` | 超時時間（秒） |
| `--offset` | 起始 offset |
