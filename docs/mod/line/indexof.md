---
url: /mod/line/indexof.md
---
# x line indexof

查找第一個包含目標字符串的行號。


::: tip
腳本開發可用 `indexof_`（支持 `--awk`/`--sh` 模式）
:::


## Examples

從標準輸入中查找 "hello" 的行號。

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

在文件中查找 "pattern" 的行號。

```sh
x line indexof pattern /path/to/file
```

## Usage

```sh
x line indexof
```