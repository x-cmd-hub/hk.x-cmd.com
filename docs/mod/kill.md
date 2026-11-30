---
url: /mod/kill.md
---
# x kill

增強版 kill 命令，支持遞歸殺死進程、按端口殺死進程、信號列表查看等功能

## Examples

以 TUI 方式查看當前系統所有可用的信號

```sh
x kill -l
```

以 JSON 格式列出所有信號

```sh
x kill -l --json
```

殺死所有監聽 80 和 443 端口的進程

```sh
x kill byport
```

警告: 遞歸殺死進程 1234 及其所有子進程

```sh
x kill tree 1234
```

警告: 使用 KILL 信號遞歸殺死進程 1234

```sh
x kill tree -s KILL 1234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x kill --ls](/mod/kill/--ls.md) | 列出可用的信號 |
| [x kill byport](/mod/kill/byport.md) | 根據端口殺死進程 (目前僅支持 80/443 端口) |
| [x kill byfp](/mod/kill/byfp.md) | 根據進程指紋驗證後殺死進程 |
| [x kill tree](/mod/kill/tree.md) | 遞歸殺死進程及其所有子進程 |
