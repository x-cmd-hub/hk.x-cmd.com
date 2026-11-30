---
url: /mod/tailer/unsub.md
---
# x tailer unsub

取消訂閲

## Examples

示例: 取消訂閲 mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

示例: 取消一次性訂閲 mymq

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## Usage

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 訂閲目錄路徑 |
| `#2` | 訂閲者名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | 取消一次性訂閲 |
