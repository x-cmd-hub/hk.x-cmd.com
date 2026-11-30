---
url: /mod/install/--withtool.md
---
# x install --withtool

使用指定的包管理器安裝


::: tip 默認查找收錄的安裝方法。加 --direct 不查找收錄的安裝方法，直接調用包管理器：
x install --withtool brew bun — 查找 brew 安裝 bun 的收錄方法

x install --withtool brew --direct bun — 直接用 brew 安裝 bun
:::


## Examples

使用 brew 安裝 vim 和 bun

```sh
x install --withtool brew vim bun
```

打印 brew 安裝 vim 和 bun 的命令但不執行

```sh
x install --withtool brew --printcmd vim bun
```

直接用 brew 安裝 bun（不查找收錄的安裝方法）

```sh
x install --withtool brew --direct bun
```

## Usage

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 包管理器名稱（brew、apt、npm、pip、go、cargo、pixi、pkgx 等） |
| `#2` | 要安裝的軟件名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--direct` | 不查找收錄的安裝方法，直接使用指定包管理器嘗試安裝 |
| `--printcmd` | 打印指定包管理器的安裝命令但不執行 |
