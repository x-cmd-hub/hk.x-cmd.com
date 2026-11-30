---
url: /mod/htop.md
---
# x htop

htop 是系統監控工具，能夠實時監控 進程、CPU、內存、磁盤和網絡使用情況。

本模組是為了幫助用户在沒有 htop 的環境中，使用 pixi 快速安裝並使用 htop。

關於 pixi，請訪問 https://prefix.dev/ 或者 'x pixi --help'。

## Examples

使用 htop 來查看進程的實時信息

```sh
x htop
```

相當於 'htop -h' 命令

```sh
x htop -- -h
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x htop --](/mod/htop/--.md) | 直接運行 htop 命令 |
