---
url: /mod/ccal/ls.md
---
# x ccal ls

以多種格式列出日曆數據（按日/周/月/年查看）。



提供的數據：
- 日/月視圖: 日期、農曆、值星、星期、節氣、休息/工作(休/工)、宜、忌、假日
- 月彙總: 年月、節氣列表、調休放假、調休上班
- 年視圖: 生肖、閏月、春節、清明、端午、中秋


::: tip
TTY 輸出表格 / Pipe 輸出 TSV 格式
:::


## Usage

```sh
x ccal ls [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 日期 (YYYY-MM-DD)、月份 (YYYY-MM) 或年份 (YYYY)。默認顯示當月。 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 以 YML 列表格式輸出。每項以 "- " 開頭，形成有效的 YAML 列表 |
| `--tsv` | 以 TSV（製表符分隔）格式輸出 |
| `--csv` | 以 CSV（逗號分隔）格式輸出 |
| `--tty` | 強制 TTY 模式（表格格式輸出） |
