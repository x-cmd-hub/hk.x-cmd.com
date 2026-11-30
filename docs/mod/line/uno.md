---
url: /mod/line/uno.md
---
# x line uno

從標準輸入中查找並打印只出現一次的行，保留第一次出現的順序。

## Examples

處理兩個數字列表和一個額外行，輸出僅出現一次的行。

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

顯示在 /bin 或 /usr/bin 中只出現一次的命令。

```sh
{ ls /bin /usr/bin; } | x line uno
```

## Usage

```sh
x line uno
```