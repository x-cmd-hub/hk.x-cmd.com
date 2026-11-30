---
url: /mod/tailer/sublist.md
---
# x tailer sublist

列出所有訂閲者

## Examples

示例: 列出所有訂閲者

```sh
x tailer sublist /tmp/subscriptions
```

示例: 僅列出一次性訂閲者

```sh
x tailer sublist --once /tmp/subscriptions
```

示例: 僅列出長期訂閲者

```sh
x tailer sublist --always /tmp/subscriptions
```

## Usage

```sh
x tailer sublist [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 訂閲目錄路徑 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | 僅列出一次性訂閲者 |
| `--always` | 僅列出長期訂閲者 |
