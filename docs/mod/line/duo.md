---
url: /mod/line/duo.md
---
# x line duo

從標準輸入中查找並打印重複的行，保留第二次出現的順序。支持 `-f 字段` 檢查特定字段和 `-s 分隔符` 自定義字段分隔符。

## Examples

處理兩個列表（1,2,3 和 5,4,3），打印重複行（3）的第二次出現。

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

顯示在 /bin 和 /usr/bin 中出現兩次及以上的命令。

```sh
{ ls /bin /usr/bin; } | x line duo
```

## Usage

```sh
x line duo
```