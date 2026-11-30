---
url: /mod/line/count.md
---
# x line count

統計標準輸入或文件的行數，相當於 `wc -l` 但只輸出數字。


::: tip
腳本開發可用 `count_`
:::


## Examples

統計多個文件的行數（打印總計）。

```sh
x line count LICENSE .gitignore
```

統計標準輸入的行數。

```sh
x line count <LICENSE
```

## Usage

```sh
x line count
```