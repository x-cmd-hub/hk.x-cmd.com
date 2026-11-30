---
url: /mod/line/uni.md
---
# x line uni

流式去重：從標準輸入讀取數據，保留首次出現的行並輸出，使用集合實現 O(1) 去重，無需排序，比 `sort | uniq` 更高效。

## Examples

對兩個數字列表（1 2 3 和 3 2 1）進行去重，輸出唯一序列 1 2 3。

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

顯示在 /bin 和 /usr/bin 中的所有命令，同名命令只顯示一次。

```sh
{ ls /bin /usr/bin; } | x line uni
```

## Usage

```sh
x line uni
```