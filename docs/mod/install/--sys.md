---
url: /mod/install/--sys.md
---
# x install --sys

使用系統包管理器安裝（brew、apt、dnf、apk 等）

## Examples

使用系統包管理器安裝 bun

```sh
x install --sys bun
```

打印系統包管理器安裝 bun 的命令

```sh
x install --sys --printcmd bun
```

直接使用系統包管理器安裝 bun（不查找收錄的安裝方法）

```sh
x install --sys --direct bun
```

## Usage

```sh
x install --sys [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要安裝的軟件名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--direct` | 不查找收錄的安裝方法，直接使用系統包管理器嘗試安裝 |
| `--printcmd`, `--dry-run` | 打印系統包管理器的安裝命令但不執行 |
