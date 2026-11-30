---
url: /mod/jq.md
---
# x jq

jq 是由 Stephen Dolan 於 2012 年開發的輕量級 JSON 處理工具。

`x jq` 是基於 jq 命令、為提升 jq 使用體驗而設計的增強模組，具體的增強性改動如下：
1. 簡化 jq 命令的安裝：在確定當前環境中沒有 jq 命令的情況下，`x jq` 會通過 x-cmd pkg 體系以一種不影響用户環境的方式下載安裝 jq 。
2. 提供 `repl` 命令：它藉助 fzf 為 jq 提供一種以交互模式讀取和探索 JSON 數據的方法。

## Examples

Example: 從 JSON 文件中提取 name 字段

```sh
x jq '.name' data.json
```

Example: 遍歷 JSON 數組中的每個元素

```sh
x jq '.items[]' data.json
```

Example: 啓用交互模式處理 x ascii 的輸出

```sh
x ascii --json | x jq r
```

Example: 啓用交互模式處理 test.json

```sh
x jq r test.json
```

Example: 創建一個新的 JSON 對象

```sh
x jq -n '{"key":"value"}'
```

Example: 篩選 age 大於 18 的用户

```sh
x jq '.[] | select(.age > 18)' users.json
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jq open](/mod/jq/open.md) | 用瀏覽器打開 jqplay.org 網站 |
| [x jq repl](/mod/jq/repl.md) | 使用交互式 JSON 查看器讀取和探索 JSON 數據 |
| [x jq --cmd](/mod/jq/--cmd.md) | 直接運行 jq 命令 |
