---
url: /mod/pacman.md
---
# x pacman

增強 pacman 命令列體驗，提供交互式 UI、鏡像源管理和代理配置功能

## Examples

使用交互式 APP 搜索和安裝軟件工具

```sh
x pacman
```

安裝 fzf

```sh
x pacman install fzf
```

更新本地數據並升級系統

```sh
x pacman -Syu
```

查看原生 pacman 命令的幫助

```sh
x pacman -- -h
```

## Usage

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `pacman` 子命令或參數選項 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--runmain`, `--` | 直接運行 pacman 命令 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pacman install](/mod/pacman/install.md) | 安裝軟件工具（交互環境下默認使用交互式 APP） |
| [x pacman browse](/mod/pacman/browse.md) | 用瀏覽器打開 pacman 的 Wiki |
| [x pacman ls](/mod/pacman/ls.md) | 列出已安裝軟件 |
| [x pacman la](/mod/pacman/la.md) | 列出可安裝的軟件 |
| [x pacman proxy](/mod/pacman/proxy.md) | 顯示或更改 pacman 當前使用的代理 |
| [x pacman mirror](/mod/pacman/mirror.md) | 顯示或更改 pacman 當前使用的鏡像 |
