---
url: /mod/ccal/info.md
---
# x ccal info

查看指定日期的詳細日曆信息，默認為當日。



提供字段：日期、農曆、農曆月大小、值星、星期、干支、節氣、下個節氣、假日、休息/工作、宜、忌


::: tip
TTY 輸出彩色日曆 / Pipe 輸出 YML 格式
:::


## Usage

```sh
x ccal info [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 日期 (YYYY-MM-DD，默認為今日) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 以 YML 格式輸出（鍵值對）。適合 AI 從管道解析 |
| `--tsv` | 以 TSV（製表符分隔）格式輸出 |
| `--csv` | 以 CSV（逗號分隔）格式輸出 |
| `--tty` | 強制 TTY 模式（彩色日曆輸出） |
