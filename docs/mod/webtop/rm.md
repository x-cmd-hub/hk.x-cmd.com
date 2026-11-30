---
url: /mod/webtop/rm.md
---
# x webtop rm

刪除 webtop 容器

## Examples

刪除容器名為 x-webtop-40000 的容器

```sh
x webtop container rm x-webtop-40000
```

刪除容器後綴名為 40000 的容器

```sh
x webtop container rm 40000
```

刪除容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container rm --id 1c574bbf68f1
```

## Usage

```sh
x webtop rm <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |
