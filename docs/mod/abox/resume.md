---
url: /mod/abox/resume.md
---
# x abox resume

恢復指定的 abox 容器


::: tip 恢復被暫停的容器，繼續運行其進程。
如果不指定容器名稱，默認恢復名為 "abox-0" 的容器。
:::


## Examples

恢復默認容器

```sh
x abox resume
```

恢復名為 mybox 的容器

```sh
x abox resume mybox
```

## Usage

```sh
x abox resume <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 容器名稱（可選，默認為 abox-0） |
