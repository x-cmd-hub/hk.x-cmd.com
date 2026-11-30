---
url: /mod/line.md
---
# x line

行處理函數


::: tip
大多數子命令有 `_` 後綴變體，將結果存入 `x_` 變量供腳本使用（如 `join_`、`count_`、`indexof_`）。
:::

::: tip
可用 `x uni`、`x uno`、`x duo` 作為 `x line uni` 等的快捷方式，屬於集合計算。
:::

::: tip
`from` 和 `split` 系列使用純 shell 實現以避免調用外部命令。字符串過大時請使用 `tr`。
:::


## Examples

流式去重（類似 `sort | uniq` 但更快）。

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

使用分隔符連接行。

```sh
seq 5 | x line join ", "
```

用前綴和後綴包裹每行。

```sh
seq 3 | x line wrap "[" "]"
```

使用 printf 格式化每行。

```sh
seq 3 | x line prf "item_%s\n"
```

將每個參數打印在新的一行。

```sh
x line prln a b c
```

將行兩兩分組（輸出：pair 1 2, pair 3 4, pair 5 6）。

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

過濾掉匹配模式的行。

```sh
seq 10 | x line minus 3 5 7
```

將冒號分隔的字符串拆分為多行。

```sh
x line from "$PATH"
```

按自定義分隔符拆分字符串。

```sh
x line split ";" "a;b;c"
```

查找第一個匹配的行號。

```sh
x line indexof pattern file.txt
```

統計文件行數。

```sh
x line count LICENSE .gitignore
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x line uni](/mod/line/uni.md) | 流式去重：從標準輸入讀取數據，保留首次出現的行並輸出，使用集合實現 O(1) 去重，無需排序，比 `sort | uniq` 更高效。 |
| [x line duo](/mod/line/duo.md) | 從標準輸入中查找並打印重複的行，保留第二次出現的順序。支持 `-f 字段` 檢查特定字段和 `-s 分隔符` 自定義字段分隔符。 |
| [x line uno](/mod/line/uno.md) | 從標準輸入中查找並打印只出現一次的行，保留第一次出現的順序。 |
| [x line join](/mod/line/join.md) | 使用指定的分隔符連接標準輸入中的所有行。支持 `--noblank` 跳過空行，以及可選的 `begin`/`end` 參數包裹每個元素。 |
| [x line wrap](/mod/line/wrap.md) | 用前綴和後綴包裹標準輸入中的每一行。 |
| [x line count](/mod/line/count.md) | 統計標準輸入或文件的行數，相當於 `wc -l` 但只輸出數字。 |
| [x line prf](/mod/line/prf.md) | 使用 printf 風格的格式字符串格式化並打印標準輸入中的每一行。 |
| [x line prln](/mod/line/prln.md) | 將參數作為單獨的行打印輸出。 |
| [x line minus](/mod/line/minus.md) | 從標準輸入過濾行，移除與指定模式匹配的行。 |
| [x line args](/mod/line/args.md) | 將標準輸入的行分組為每 n 行一批，使用 shell 函數處理每批數據。 |
| [x line arg1](/mod/line/arg1.md) | 將標準輸入的每行作為 $1 傳給 shell 函數，每次處理一行。 |
| [x line from](/mod/line/from.md) | 解析分隔字符串並將每個元素打印在新的一行。自動識別冒號、逗號或空格作為分隔符。 |
| [x line fromcomma](/mod/line/fromcomma.md) | 解析逗號分隔的字符串並將每個元素打印在新的一行。 |
| [x line fromcolon](/mod/line/fromcolon.md) | 解析冒號分隔的字符串並將每個元素打印在新的一行。 |
| [x line fromeq](/mod/line/fromeq.md) | 解析等號分隔的字符串並將每個元素打印在新的一行。常用於解析 key=value 形式的數據，如環境變量。 |
| [x line split](/mod/line/split.md) | 使用指定的分隔符拆分字符串並將每個元素打印在新的一行。 |
| [x line indexof](/mod/line/indexof.md) | 查找第一個包含目標字符串的行號。 |
| [x line contain](/mod/line/contain.md) | 檢查文件或標準輸入是否包含目標字符串，找到則返回 0。 |
