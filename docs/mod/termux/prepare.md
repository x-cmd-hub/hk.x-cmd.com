---
url: /mod/termux/prepare.md
---
# x termux prepare

安裝必要的包以更好地在 termux 中運行 x-cmd

## Examples

安裝所有推薦的包以更好地在 termux 中運行 x-cmd, 等同於 x termux prep all

```sh
x termux prep
```

安裝最小的推薦包以更好地在 termux 中運行 x-cmd

```sh
x termux prep min
```

## Usage

```sh
x termux prepare|prep <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要安裝的包的集合 ( 默認是 all, 候選: min, all ) |
