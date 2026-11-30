---
url: /mod/tailer/sub.md
---
# x tailer sub

訂閲消息到指定隊列

## Examples

示例: 訂閲 mymq 隊列

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

示例: 一次性訂閲 mymq 隊列

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## Usage

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 訂閲目錄路徑 |
| `#2` | 訂閲者名稱 |
| `#3` | 消息隊列文件夾路徑 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | 一次性訂閲，發佈後即自動取消訂閲 |
