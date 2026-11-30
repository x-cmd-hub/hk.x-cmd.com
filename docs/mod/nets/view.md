---
url: /mod/nets/view.md
---
# x nets view

顯示指定表的詳細信息，支持交互式選擇或直接指定表名

## Examples

啓動交互模式，選擇要查看的表

```sh
x nets view
```

查看 internet 表（TCP/UDP 連接）的信息

```sh
x nets view internet
```

以 CSV 格式輸出 route 表的信息

```sh
x nets view --tsv route
```

## Usage

```sh
x nets view|v <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要查看的表名 |
