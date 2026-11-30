---
url: /mod/lsof.md
---
# x lsof

為 lsof 設計的增強模組，提供更直觀的交互體驗和更靈活的數據輸出。

它支持以 TUI 應用方式查看打開的文件，結合了 fzf 實現交互式搜索，支持導出為 TSV、CSV 或原始數據格式，便於進一步處理。

## Examples

如果標準輸出連接到終端，則以文本用户界面 (TUI) 的形式顯示打開的文件；否則，以製表符分隔值 (TSV) 格式輸出

```sh
x lsof
```

使用 fzf 交互式搜索和查看打開的文件

```sh
x lsof fz
```

以 TSV (製表符分隔值) 格式列出打開的文件

```sh
x lsof --tsv
```

以 TUI 應用方式查看打開的文件

```sh
x lsof --app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lsof fz](/mod/lsof/fz.md) | 使用 fzf 交互式搜索和查看打開的文件 |
