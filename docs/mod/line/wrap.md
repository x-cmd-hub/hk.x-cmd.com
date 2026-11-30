---
url: /mod/line/wrap.md
---
# x line wrap

用前綴和後綴包裹標準輸入中的每一行。


::: tip
腳本開發可用 `wrap_`
:::


## Examples

用方括號包裹行。

```sh
seq 3 | x line wrap "[" "]"
```

用雙引號包裹行。

```sh
seq 3 | x line wrap "\"" "\""
```

## Usage

```sh
x line wrap
```