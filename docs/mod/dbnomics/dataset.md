---
url: /mod/dbnomics/dataset.md
---
# x dbnomics dataset

查詢數據集

## Examples

示例: 列出 ECB 的所有數據集

```sh
x dbnomics dataset ECB
```

示例: 限制返回 20 個數據集

```sh
x dbnomics dataset --limit 20 ECB
```

示例: 獲取 ECB/CIS 數據集詳情

```sh
x dbnomics dataset ECB CIS
```

## Usage

```sh
x dbnomics dataset [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 提供者代碼 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--limit` | 返回項目數量 |
| `--offset` | 跳過的項目數量 |
