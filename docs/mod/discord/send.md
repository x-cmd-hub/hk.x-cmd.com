---
url: /mod/discord/send.md
---
# x discord send

發送消息

## Examples

發送文本類型的消息到你的 discord

```sh
x discord send <content>
```

上傳本地文件到你的 discord

```sh
x discord send file <file_path>
```

## Usage

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--text` |  | 發送文本類型的消息 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--file` | 發送本地文件 |
| `--card` | 發送卡片類型的消息 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | 發送原始的 JSON 數據 |


### x discord send --raw

發送原始的 JSON 數據


- **Examples**:

發送 markdown 消息到 Discord 羣

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

從文件中讀取 JSON 數據併發送消息

```sh
cat markdown.json | x discord send --raw -
```

- **Usage**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發送的原始 JSON 消息內容，可以使用 "-" 從標準輸入讀取 JSON 數據 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式輸出 |
| `--webhook` | 指定羣機器人發送消息所用的 webhook |
