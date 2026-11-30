---
url: /mod/feishu/parse.md
---
# x feishu parse

解析飛書消息數據，自動下載媒體文件

## Examples

解析羣 oc_xxxxx 第 1 到 10 行消息記錄

```sh
x feishu bot parse oc_xxxxx 1:10
```

解析羣 oc_xxxxx 第 5 行起的消息記錄

```sh
x feishu bot parse oc_xxxxx 5
```

## Usage

```sh
x feishu parse <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 飛書羣或會話 ID |
| `#2` | 消息行號範圍，格式為 start:end 或 start |
