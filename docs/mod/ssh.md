---
url: /mod/ssh.md
---
# x ssh

為 SSH 連接提供增強功能，支持向遠程主機部署 x-cmd 工具。

## Examples

示例: 向遠程主機部署 x-cmd 工具

```sh
x ssh setup user@hostname
```

## Usage

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 主機 |
| `#n` | 繼承 `ssh` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ssh setup](/mod/ssh/setup.md) | 向遠程主機部署 x-cmd 工具 |
