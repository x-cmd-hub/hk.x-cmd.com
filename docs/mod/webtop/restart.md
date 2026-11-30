---
url: /mod/webtop/restart.md
---
# x webtop restart

重啓 webtop 容器

## Examples

重啓容器名為 x-webtop-40000 的容器

```sh
x webtop container restart x-webtop-40000
```

重啓容器後綴名為 40000 的容器

```sh
x webtop container restart 40000
```

重啓容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container restart --id 1c574bbf68f1
```

## Usage

```sh
x webtop restart <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |
