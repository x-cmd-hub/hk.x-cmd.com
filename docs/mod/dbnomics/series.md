---
url: /mod/dbnomics/series.md
---
# x dbnomics series

查詢時間序列

## Examples

示例: 列出 ECB/CIS 數據集的所有序列

```sh
x dbnomics series ECB CIS
```

示例: 包含觀測值

```sh
x dbnomics series --observations ECB CIS
```

示例: 獲取特定序列的觀測值

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## Usage

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 提供者代碼 |
| `#2` | 數據集代碼 |
| `#3` | 序列代碼（可選） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--observations` | 返回觀測值 |
| `--facets` | 返回維度統計 |
| `--no-metadata` | 不返回元數據 |
| `--format` | 輸出格式 (json, csv) |
| `--align-periods` | 對齊所有時間序列的週期 |
| `--dimensions` | JSON 維度過濾對象 |
| `--q` | 全文搜索查詢 |
| `--limit` | 返回項目數量 (最大 1000) |
| `--offset` | 跳過的項目數量 |
