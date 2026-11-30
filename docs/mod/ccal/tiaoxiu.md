---
url: /mod/ccal/tiaoxiu.md
---
# x ccal tiaoxiu

查看從指定日期開始的放假安排。



輸出字段：日期、星期、休息/工作(假/工/休)、原因
- 假 = 假日（法定假日或假期相鄰週末）
- 工 = 工作日（調休上班）
- 休 = 休息日（普通週末）


::: tip
TTY 輸出彩色表格 / Pipe 輸出 TSV 格式
:::


## Examples

查看未來30天放假安排

```sh
x ccal tiaoxiu -n 30
```

查看全年放假和週末

```sh
x ccal tiaoxiu -n 365 2026-01
```

只顯示假期和調休日，排除普通週末休息

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

## Usage

```sh
x ccal tiaoxiu [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 開始日期 (YYYY-MM-DD，默認為今日) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-n`, `--count` | 向前查看的天數（默認：50天） |
| `--hide-plain-rest` | 排除普通週末休息日（休），只顯示假期（假）和調休上班日（工） |
| `--yml` | 以 YML 列表格式輸出 |
| `--tsv` | 以 TSV（製表符分隔）格式輸出 |
| `--csv` | 以 CSV（逗號分隔）格式輸出 |
| `--tty` | 強制 TTY 模式（表格格式輸出） |
