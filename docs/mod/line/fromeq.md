---
url: /mod/line/fromeq.md
---
# x line fromeq

解析等號分隔的字符串並將每個元素打印在新的一行。常用於解析 key=value 形式的數據，如環境變量。


::: tip
腳本開發可用 `fromeq_`
:::


## Examples

解析等號分隔的字符串，每個打印在新的一行。

```sh
x line fromeq "a=b=c"
```

解析環境變量（如 HOME=/home/user）。

```sh
x line fromeq "$HOME"
```

## Usage

```sh
x line fromeq
```