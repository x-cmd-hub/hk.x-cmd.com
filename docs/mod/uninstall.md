---
url: /mod/uninstall.md
---
# x uninstall

在不同的操作系統中快速查詢已安裝的軟件，並進行卸載


::: tip
目前僅支持以下包管理器：brew, scoop, apt, dnf, apk, pacman, pixi, xpkg
:::


## Examples

使用交互式 APP 列出已安裝軟件，並進行卸載

```sh
x uninstall
```

卸載 brew 安裝的 bat

```sh
x uninstall brew bat
```

卸載 x-cmd

```sh
x uninstall self
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x uninstall ls](/mod/uninstall/ls.md) | 列出系統包管理器以及第三方包管理器安裝的軟件 |
| [x uninstall rm](/mod/uninstall/rm.md) | 卸載指定包管理器安裝的軟件 |
| [x uninstall self](/mod/uninstall/self.md) | 卸載 x-cmd |
