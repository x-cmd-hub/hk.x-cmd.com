---
url: /mod/line/arg1.md
---
# x line arg1

將標準輸入的每行作為 $1 傳給 shell 函數，每次處理一行。

## Examples

為每行添加 "item" 前綴（輸出 "item 1"、"item 2" 等）。

```sh
seq 5 | x line arg1 'echo item $1'
```

處理每行並顯示 $1 的值。

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## Usage

```sh
x line arg1
```