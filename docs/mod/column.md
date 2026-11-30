---
url: /mod/column.md
---
# x column

GNU `column` 的 awk 重新實現，100% 兼容 — 把分隔文本對齊成表格，或把多行輸入排成多列；TTY 自動給標題行反色，table 模式支持每列獨立配色 + 每 N 行下劃線


::: tip
直接當 `column` 用：`x column -t -s : file` 就是 GNU `column -t -s : file`，選項在前
:::

::: tip
`--tsv` 是 `-t -s $'\t'` 的簡寫；`--csv` 是先 `x tsv fromcsv` 轉 TSV 再 `-t -s $'\t'`，自動處理引號包裹的字段
:::

::: tip
默認分隔符是空白（空格 / Tab），連續空白自動合併（和 GNU column 一樣）；想要保留空單元格加 -n
:::

::: tip
不帶 -t 是填充模式：每行一條記錄，按 -c 寬度排成多列（默認讀終端寬度，80 兜底），適合 `ls | x column` 這種場景
:::

::: tip
着色是 TTY 感知的：stdout 是終端就給標題行（第 1 行）上 `\033[7m...\033[0m` 反相高亮，其餘行原樣，是管道就關色（保證 grep / 二次處理不帶亂碼）
:::

::: tip
NO_COLOR=1 關色，--color 強制開，--no-color 強制關
:::

::: tip
內部純 shell + awk：解析在 shell 裏做，對齊/反色邏輯在 lib/awk/table.awk 和 lib/awk/fill.awk 裏
:::

::: tip
適用於無 column 的環境（busybox 容器、Alpine 鏡像、最小化 rootfs）：只要有 dash + awk 就能跑，零額外依賴
:::


## Examples

示例: 表格化 /etc/passwd 的 TSV 輸出

```sh
x passwd --tsv | x column --tsv
```

示例: 表格化 epoch river 輸出（pipe 時自動 TSV）

```sh
x epoch river | x column --tsv
```

示例: 表格化 CSV 輸出（--csv 內置引號包裹字段的處理）

```sh
x csv file.csv | x column --csv
```

示例: 表格化 ps 輸出（默認空白分隔，連續空白自動合併）

```sh
ps -eo pid,user,comm | x column -t
```

場景: 不帶 -t：把 ls 輸出排成多列（按終端寬度）

```sh
ls | x column
```

場景: 強制不要顏色（遵循 NO_COLOR 約定）

```sh
NO_COLOR=1 x column -t -s : file
```

場景: 強制帶顏色輸出，pipe 給 less -R 翻看

```sh
x column -t -s : --color file | less -R
```

## Usage

```sh
x column
```