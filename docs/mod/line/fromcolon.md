---
url: /mod/line/fromcolon.md
---
# x line fromcolon

解析冒號分隔的字符串並將每個元素打印在新的一行。


::: tip
腳本開發可用 `fromcolon_`
:::


## Examples

解析冒號分隔的值，每個打印在新的一行。

```sh
x line fromcolon "a:b:c:d"
```

解析 PATH 環境變量。

```sh
x line fromcolon "$PATH"
```

## Usage

```sh
x line fromcolon
```