---
url: /mod/telegram/parse.md
---
# x telegram parse

解析 Telegram 消息數據，自動下載媒體文件

## Examples

解析羣 -967810017 第 1 到 10 行消息記錄

```sh
x telegram parse -967810017 1:10
```

解析羣 -967810017 第 5 行起的消息記錄

```sh
x telegram parse -967810017 5
```

## Usage

```sh
x telegram parse <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Telegram 羣 ID 或頻道 ID |
| `#2` | 消息行號範圍，格式為 start:end 或 start |
