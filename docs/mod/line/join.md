---
url: /mod/line/join.md
---
# x line join

使用指定的分隔符連接標準輸入中的所有行。支持 `--noblank` 跳過空行，以及可選的 `begin`/`end` 參數包裹每個元素。


::: tip
腳本開發可用 `join_`
:::


## Examples

使用逗號和空格連接行。

```sh
echo -e "a\nb\nc" | x line join ", "
```

使用管道符連接行。

```sh
seq 3 | x line join " | "
```

連接行時跳過空行。

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## Usage

```sh
x line join
```