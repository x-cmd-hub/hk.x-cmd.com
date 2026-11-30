---
url: /mod/ccal/around.md
---
# x ccal around

查看指定日期前後7天（共15天）的日曆數據。



提供數據：日期、農曆、值星、星期、節氣、休息/工作(休/工)、宜、忌、假日


::: tip
TTY 輸出表格 / Pipe 輸出 TSV 格式
:::


## Usage

```sh
x ccal around [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 日期 (YYYY-MM-DD，默認為今日) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 以 YML 列表格式輸出。每項以 '- ' 開頭，形成有效的 YAML 列表 |
| `--tsv` | 以 TSV（製表符分隔）格式輸出 |
| `--csv` | 以 CSV（逗號分隔）格式輸出 |
| `--tty` | 強制 TTY 模式（表格格式輸出） |
