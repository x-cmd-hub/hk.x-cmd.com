---
url: /mod/ncdu.md
---
# x ncdu

ncdu（NCurses Disk Usage）是一個磁盤使用量分析器。

本模組優先使用本地 ncdu 命令；若無，將通過 pkg 下載並運行，無需安裝，不影響環境和系統依賴。

## Examples

使用 ncdu 來查看當前目錄的磁盤使用量

```sh
x ncdu
```

相當於 'ncdu -h' 命令

```sh
x ncdu -- -h
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ncdu --](/mod/ncdu/--.md) | 直接運行 ncdu 命令 |
