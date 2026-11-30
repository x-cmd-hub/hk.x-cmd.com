---
url: /mod/sysctl.md
---
# x sysctl

為 sysctl 設計的增強模組，旨在提供更直觀的方式來查看內核參數。

它支持交互式模式、多種輸出格式以及靈活的過濾功能，極大地簡化了內核參數的查看和分析。

## Examples

如果標準輸出連接到終端，則以文本用户界面 (TUI) 的形式顯示內核參數；否則，以製表符分隔值 (TSV) 格式輸出

```sh
x sysctl
```

使用 fzf 交互式地搜索和查看內核參數

```sh
x sysctl fz
```

以 TSV (製表符分隔值) 格式列出內核參數

```sh
x sysctl --tsv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sysctl fz](/mod/sysctl/fz.md) | 使用 fzf 交互式地搜索和查看內核參數 |
