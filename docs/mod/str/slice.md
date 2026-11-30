---
url: /mod/str/slice.md
---
# x str slice

截取字符串片段（索引從 0 開始）。兩種風格：
- slice: Python 風格，用冒號分隔起止位置（如 1:3、0:-1），負數索引從末尾計數
- substr: C 風格，參數為起始位置和長度（如 substr str 2 3）

## Usage

```sh
x str slice|substr
```