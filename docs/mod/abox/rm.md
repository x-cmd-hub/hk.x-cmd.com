---
url: /mod/abox/rm.md
---
# x abox rm

刪除指定的 abox 容器


::: tip 強制刪除容器，即使容器正在運行。
如果不指定容器名稱，默認刪除名為 "abox-0" 的容器。
:::


## Examples

刪除默認容器 abox-0

```sh
x abox rm
```

刪除名為 mybox 的容器

```sh
x abox rm mybox
```

## Usage

```sh
x abox rm [OPTIONS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器名稱 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-n`, `--name` |  | 容器名稱 |
