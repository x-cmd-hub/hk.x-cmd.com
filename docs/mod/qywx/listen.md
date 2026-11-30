---
url: /mod/qywx/listen.md
---
# x qywx listen

監聽企業微信消息（WebSocket 長連接）

## Examples

啓動監聽（輸出到 stdout）

```sh
x qywx listen
```

以 JSON 格式輸出消息

```sh
x qywx listen --json
```

啓動監聽並保存消息到文件

```sh
x qywx listen --fp
```

## Usage

```sh
x qywx listen [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | 將接收到的消息保存到數據文件 |
| `--json` | 以 JSON 格式輸出 |
