---
url: /mod/line/args.md
---
# x line args

將標準輸入的行分組為每 n 行一批，使用 shell 函數處理每批數據。

## Examples

每兩行分為一組，輸出 "group 1 2"、"group 3 4"、"group 5 6"。

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

每三行分為一組，輸出 "batch 1 2 3"、"batch 4 5 6"、"batch 7 8 9"。

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## Usage

```sh
x line args
```