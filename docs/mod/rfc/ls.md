---
url: /mod/rfc/ls.md
---
# x rfc ls

列出 RFC 所有的文檔


::: tip
管道篩選 RFC:輸出默認 TSV,直接 grep/awk/jq 處理
:::

::: tip
做數據分析或導入 Excel/pandas:加 --csv 拿 CSV
:::

::: tip
tty 下想交互瀏覽:省略 flag,默認就是交互式 TUI
:::


## Examples

輸出 CSV 導入 Excel/pandas

```sh
x rfc ls --csv
```

tty 下啓動交互式 TUI 瀏覽

```sh
x rfc ls --app
```

## Usage

```sh
x rfc ls [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | 輸出 CSV (適合表格軟件或 pandas 導入) |
| `--tsv` | 輸出 TSV —— 管道默認格式,顯式指定用 |
| `--app` | 啓動交互式 TUI (tty 時默認) |
