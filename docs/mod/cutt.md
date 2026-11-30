---
url: /mod/cutt.md
---
# x cutt

從數據表中選擇行列範圍輸出. 本命令目標是簡化日常諸如 awk 'NR&gt;3{ print $1, $5, $6 }' 的使用.

## Examples

從空格分隔的數據中選取第 1-3 行、第 2 列

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2
```

`x ascii` 輸出 TSV 表格到管道；`x cutt --tab` 選取第 100 行到倒數第 10 行，以及第 1、3、6 至末列

```sh
x ascii | x cutt --tab 100:-10 1,3,6:
```

使用 -d 指定冒號分隔符，選取所有行的第 2 列

```sh
printf 'a1:b1:c1
a2:b2:c2
' | x cutt -d : : 2
```

輸出矩陣數據中第 1 至 3 行的第二列數據

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2

```

輸出矩陣數據中第 1, 3 行的第二列數據

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1,3 2

```

使用 --tab 模式處理 tab 分隔的數據並輸出指定列

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --tab : 1,3

```

使用 --normal 忽略 tab 檢測，強制按空白字符分隔並以空格連接輸出

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --normal : 1,3

```

使用 -d 指定冒號作為列分隔符

```sh
printf 'a1:b1:c1\na2:b2:c2\na3:b3:c3\n' | x cutt -d : : 2

```

## Usage

```sh
x cutt [OPTIONS] [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 行範圍 [起始行:結束行]。起始行和結束行都是基於 1 的索引。可以使用單個數字表示單行。負數表示從文件末尾的偏移量（例如，-1 是最後一行，-2 是倒數第二行）。範圍是包含起始行和結束行的. |
| `#2` | 列範圍 [起始列:結束列]。起始列和結束列都是基於 1 的索引。可以使用單個數字表示單列。負數表示從行尾的偏移量（例如，-1 是最後一列，-2 是倒數第二列）。範圍是包含起始列和結束列的。 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-d` |  | 指定用於分隔輸入數據中列的定界符字符或字符串。如果省略，命令將嘗試自動檢測定界符。 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--auto` | 默認模式。自動檢測首行是否包含 tab 字符 (\\t)：若包含，則輸入和輸出的列分隔符均設為 tab；若不包含，則採用 AWK 默認的空白字符分隔（空格、TAB 等）。 |
| `--tab`, `--tsv` | 強制將輸入和輸出的列分隔符均設為 \\t (tab)。 |
| `--normal` | 使用 AWK 默認的列分隔符模式。字段按空白字符（空格、TAB 等）分割，輸出時字段間以單個空格連接。不進行自動檢測。 |
