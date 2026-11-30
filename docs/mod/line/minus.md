---
url: /mod/line/minus.md
---
# x line minus

從標準輸入過濾行，移除與指定模式匹配的行。

## Examples

從序列 1 到 5 中移除包含 '2' 的行。

```sh
seq 5 | x line minus 2
```

從序列中移除多行（3、5、7）。

```sh
seq 10 | x line minus 3 5 7
```

## Usage

```sh
x line minus
```