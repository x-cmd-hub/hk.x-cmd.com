---
url: /mod/line/split.md
---
# x line split

使用指定的分隔符拆分字符串並將每個元素打印在新的一行。


::: tip
腳本開發可用 `split_`
:::


## Examples

拆分分號分隔的字符串。

```sh
x line split ";" "a;b;c"
```

按多字符分隔符拆分。

```sh
x line split "::" "one::two::three"
```

## Usage

```sh
x line split
```