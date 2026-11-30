---
url: /mod/dbnomics/alias.md
---
# x dbnomics alias

查看預置指標別名映射表

## Examples

示例: 列出所有預置別名

```sh
x dbnomics alias
```

示例: 搜索 CPI 相關別名

```sh
x dbnomics alias cpi
```

示例: CSV 格式輸出，適合表格軟件或腳本處理

```sh
x dbnomics alias --csv
```

## Usage

```sh
x dbnomics alias [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 搜索關鍵詞（可選） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | CSV 格式輸出 |
| `--tsv` | TSV 格式輸出 |
| `--json` | JSON 格式輸出 |
