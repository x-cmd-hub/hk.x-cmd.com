---
url: /mod/weixin/parse.md
---
# x weixin parse

解析微信消息數據，自動下載並解密媒體文件

## Examples

解析第 1 到 10 行消息記錄

```sh
x weixin parse 1:10
```

解析第 5 行起的消息記錄

```sh
x weixin parse 5
```

## Usage

```sh
x weixin parse <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 消息行號範圍，格式為 start:end 或 start |
