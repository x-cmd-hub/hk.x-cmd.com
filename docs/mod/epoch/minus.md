---
url: /mod/epoch/minus.md
---
# x epoch minus

計算時間戳差值，支持人類可讀格式輸出


::: tip
想知道任務跑了多久？開頭 `start=$(x epoch ms)`，結尾 `x epoch minus "$start"`；加 -H 出 1h30m 格式
:::

::: tip
想對比兩個時間戳？`x epoch minus 1710000000 1700000000` 直接給差值
:::


## Examples

示例: 該時間戳距今的秒數

```sh
x epoch minus 1710000000
```

示例: 兩個時間戳的差值（10,000 秒）

```sh
x epoch minus 1710000000 1700000000
```

示例: 以 1h30m 格式輸出時間差

```sh
x epoch minus -H 1710000000
```

## Usage

```sh
x epoch minus
```