---
url: /mod/dbnomics/search.md
---
# x dbnomics search

全文搜索數據集


::: tip
search 結果通常不夠精確，建議優先用 provider → dataset → series 路徑查找數據。
:::


## Examples

示例: 搜索 GDP France

```sh
x dbnomics search "GDP France"
```

示例: JSON 格式輸出搜索結果，適合程序處理

```sh
x dbnomics search --json "unemployment"
```

## Usage

```sh
x dbnomics search [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 搜索關鍵詞 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--limit` | 返回項目數量 (最大 100) |
| `--offset` | 跳過的項目數量 |
