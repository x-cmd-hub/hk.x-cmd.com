---
url: /mod/abox/pause.md
---
# x abox pause

暫停指定的 abox 容器


::: tip 暫停容器會凍結其進程，但不停止容器。
如果不指定容器名稱，默認暫停名為 "abox-0" 的容器。
:::


## Examples

暫停默認容器

```sh
x abox pause
```

暫停名為 mybox 的容器

```sh
x abox pause mybox
```

## Usage

```sh
x abox pause <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器名稱（可選，默認為 abox-0） |
