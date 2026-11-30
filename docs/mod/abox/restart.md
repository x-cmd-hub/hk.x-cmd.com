---
url: /mod/abox/restart.md
---
# x abox restart

重啓指定的 abox 容器


::: tip
如果不指定容器名稱，默認重啓名為 "abox-0" 的容器。
:::


## Examples

重啓默認容器 abox-0

```sh
x abox restart
```

重啓名為 mybox 的容器

```sh
x abox restart mybox
```

## Usage

```sh
x abox restart <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器名稱（可選，默認為 abox-0） |
