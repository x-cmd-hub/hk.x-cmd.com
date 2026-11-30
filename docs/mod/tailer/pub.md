---
url: /mod/tailer/pub.md
---
# x tailer pub

向所有訂閲者發佈消息

## Examples

示例: 向所有訂閲者發佈消息

```sh
x tailer pub /tmp/subscriptions "hello world"
```

示例: 僅向一次性訂閲者發佈消息

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## Usage

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 訂閲目錄路徑 |
| `#2` | 要發佈的消息（不能包含換行符） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | 僅向一次性訂閲者發佈消息 |
