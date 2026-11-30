---
url: /mod/jina/search.md
---
# x jina search

從網絡中搜索查詢，並返回前五條數據

## Usage

```sh
x jina search|s [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 搜索的內容 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-i`, `--index` |  | 指定返回第幾條數據 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | 以 json 格式輸出結果 |
| `-y`, `--yml` | 以 yml 格式輸出結果 |
| `-c`, `--csv` | 以 csv 格式輸出結果 |
| `--app` | 使用交互式 UI 查看 |
