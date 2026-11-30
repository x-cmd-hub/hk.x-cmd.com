---
url: /mod/seq/awk.md
---
# x seq awk

使用 `x seq awk <range> '<awk-body>'` 運行完整的 awk 程序。迭代由 awk 內部驅動。awk 主體需定義 `iter(e)` 函數體（默認：`{ print e; }`）。可包含 BEGIN/END 塊用於初始化和收尾。

## Examples

使用完整 awk 模式輸出 2, 4, 6, 8, 10。

```sh
x seq awk 1:5 '{ print e * 2; }'
```

計算 1 到 5 的總和並輸出結果。

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## Usage

```sh
x seq awk
```