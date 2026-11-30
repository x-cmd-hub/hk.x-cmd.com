---
url: /mod/yq.md
---
# x yq

yq (YAML Query) 是一個輕量級的 YAML、JSON、XML 處理器，主要用於查詢和提取 YAML 數據。

`x yq` 是基於 yq 命令、為提升 yq 使用體驗而設計的增強模組，具體的增強性改動如下：
1. 簡化 yq 命令的安裝：在確定當前環境中沒有 yq 命令的情況下，`x yq` 會通過 x-cmd pkg 體系以一種不影響用户環境的方式下載安裝 yq 。
2. 提供 `repl` 命令：它藉助 fzf 為 yq 提供一種以交互模式讀取和探索 YAML 數據的方法。

## Examples

啓用交互模式處理 `x ascii --yml` 命令的結果

```sh
x ascii --yml | x yq r
```

啓用交互模式處理 test.yml

```sh
x yq r test.yml
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x yq repl](/mod/yq/repl.md) | 使用交互式 YAML 查看器讀取和探索 YAML 數據 |
| [x yq --cmd](/mod/yq/--cmd.md) | 直接運行 yq 命令 |
