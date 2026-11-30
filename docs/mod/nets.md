---
url: /mod/nets.md
---
# x nets

nets 是一個為 netstat 命令設計的增強模組，旨在提供更直觀的方式來顯示網絡統計信息。

它支持交互式模式、多種輸出格式以及靈活的過濾功能，極大地簡化了網絡狀態的查看和分析。

## Examples

啓動交互模式，選擇要查看的表，等同於 'x nets view'

```sh
x nets
```

更新所有表的數據

```sh
x nets update
```

查看 internet 表（TCP/UDP 連接）的信息

```sh
x nets view internet
```

以 CSV 格式輸出 route 表的信息

```sh
x nets view --tsv route
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x nets view](/mod/nets/view.md) | 顯示指定表的詳細信息，支持交互式選擇或直接指定表名 |
| [x nets update](/mod/nets/update.md) | 更新所有表的數據 |
| [x nets ls](/mod/nets/ls.md) | 列出所有可用的表 |
