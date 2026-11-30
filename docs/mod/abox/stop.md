---
url: /mod/abox/stop.md
---
# x abox stop

停止指定的 abox 容器


::: tip
如果不指定容器名稱，默認停止名為 "abox-0" 的容器。
:::


## Examples

停止默認容器 abox-0

```sh
x abox stop
```

停止名為 mybox 的容器

```sh
x abox stop mybox
```

## Usage

```sh
x abox stop <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器名稱（可選，默認為 abox-0） |
