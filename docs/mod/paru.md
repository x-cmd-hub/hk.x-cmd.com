---
url: /mod/paru.md
---
# x paru

`x paru` 是一個為 Arch Linux 用户設計的 `paru` AUR 助手增強工具。它通過集成 `fzf` 這一強大的交互式模糊搜索工具，極大地簡化了軟件包的查找、選擇和安裝流程。

將 `paru` 的常用功能封裝成更直觀的子命令，如 `ls`（列出已安裝的包）和 `info`（查看包的詳細信息），從而為用户提供一個更高效、更友好的包管理體驗。

## Examples

使用 fzf 作為交互式 UI 來選擇需要安裝的應用

```sh
x paru fz
```

查看 'x-cmd' 包的詳細信息

```sh
x paru info x-cmd
```

查看軟件包列表

```sh
x paru ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x paru fz](/mod/paru/fz.md) | 使用 fzf 作為交互式 UI 來選擇需要安裝的應用 |
| [x paru ls](/mod/paru/ls.md) | 查看軟件包列表 |
| [x paru info](/mod/paru/info.md) | 查看軟件的詳細信息 |
