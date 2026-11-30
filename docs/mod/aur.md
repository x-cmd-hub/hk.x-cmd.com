---
url: /mod/aur.md
---
# x aur

x aur 是一個為 Arch Linux 用户設計的 AUR 輔助工具，結合 fzf 提供了一個流暢的交互式 UI，讓用户可以直觀地篩選和選擇軟件包。

此外，它還提供了查看熱門軟件包排行 (top) 和分析包受歡迎程度 (stat) 的功能，幫助用户快速定位 AUR 中高質量和流行的應用。

## Examples

使用 fzf 交互式搜索和查看軟件包列表，等同於 'x aur fz'

```sh
x aur
```

查看 'x-cmd' 包的詳細信息

```sh
x aur info x-cmd
```

查看 AUR 中最受歡迎的前 200 個應用

```sh
x aur top 200
```

以 TSV (製表符分隔值) 格式列出軟件包列表

```sh
x aur ls --csv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x aur fz](/mod/aur/fz.md) | 使用 fzf 交互式搜索和查看軟件包列表 |
| [x aur info](/mod/aur/info.md) | 查看軟件的詳細信息 |
| [x aur ls](/mod/aur/ls.md) | 查看軟件包列表 |
| [x aur top](/mod/aur/top.md) | 列出最受歡迎的軟件包（默認顯示 1000 個） |
| [x aur update](/mod/aur/update.md) | 更新 AUR 軟件包列表 |
| [x aur stat](/mod/aur/stat.md) | 統計並展示 AUR 軟件包受歡迎程度的區間分佈，包括最受歡迎值和各區間內的包數量 |
