---
url: /mod/man.md
---
# x man

增強版 man 命令，交互式瀏覽和搜索 man 文檔，並提供 tldr 快速參考與命令列解釋

## Examples

示例: 使用 fzf 交互式瀏覽所有 man 文檔

```sh
x man
```

示例: 查看 ssh 命令的 man 文檔

```sh
x man ssh
```

示例: 查看 ssh 的 tldr 快速參考文檔

```sh
x man :ssh
```

示例: 搜索包含 'disk' 關鍵字的 man 文檔

```sh
x man -k disk
```

示例: 使用 fzf 列出並選擇 man 文檔

```sh
x man --fzf
```

示例: 使用 mankier 解釋 tar 命令選項

```sh
x man --explain "tar -czvf"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x man -k](/mod/man/-k.md) | 在 man 文檔中查找關鍵字 |
| [x man --explain](/mod/man/--explain.md) | 使用 mankier 解釋命令 |
| [x man --fzf](/mod/man/--fzf.md) | 使用 fzf 列出當前系統上所有的 man 文檔 |
