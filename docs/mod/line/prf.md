---
url: /mod/line/prf.md
---
# x line prf

使用 printf 風格的格式字符串格式化並打印標準輸入中的每一行。

## Examples

為每行添加 "item_" 前綴。

```sh
seq 3 | x line prf "item_%s\n"
```

使用自定義模式格式化每行。

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## Usage

```sh
x line prf
```