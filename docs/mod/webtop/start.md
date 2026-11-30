---
url: /mod/webtop/start.md
---
# x webtop start

啓動已停止的 webtop 容器

## Examples

啓動容器名為 x-webtop-40000 的容器

```sh
x webtop container start x-webtop-40000
```

啓動容器後綴名為 40000 的容器

```sh
x webtop container start 40000
```

啓動容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container start --id 1c574bbf68f1
```

## Usage

```sh
x webtop start <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |
