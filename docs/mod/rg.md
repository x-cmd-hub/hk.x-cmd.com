---
url: /mod/rg.md
---
# x rg

rg（ripgrep）是類似於 grep 的現代化搜索工具，支持以遞歸的方式在當前目錄中搜索與 regex 模式匹配的行。

`x rg` 是基於 rg 命令、為提升 rg 使用體驗而設計的增強模組，具體的增強性改動如下：
1. 簡化 rg 命令的安裝：在確定當前環境中沒有 rg 命令的情況下，`x rg` 會通過 x-cmd pkg 體系以一種不影響用户環境的方式下載安裝 rg 。
2. 提供 `--fzfapp` 命令：它藉助 fzf 提供了一種以交互模式使用 rg 命令的方法。


::: tip 交互模式下的快捷功能鍵：
`alt-a`: 選中所有匹配項

`alt-d`: 取消選擇所有已選中的項

`ctrl-/`: 隱藏或顯示預覽窗口

`ctrl-o`: 使用編輯器編輯已選中的項

`ctrl-t`: 切換為 Ripgrep 或 Fzf 搜索模式
:::


## Examples

使用 fzf 為 rg 提供交互式 APP 搜索當前目錄

```sh
x rg
```

使用 fzf 為 rg 提供交互式 APP 處理 `x ascii` 命令的結果

```sh
x ascii | x rg
```

使用 fzf 為 rg 提供交互式 APP 搜索指定目錄或文件

```sh
x rg --fzfapp ~/.x-cmd.root
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x rg --fzfapp](/mod/rg/--fzfapp.md) | 使用 fzf 為 rg 提供交互式 APP |
| [x rg --cmd](/mod/rg/--cmd.md) | 直接運行 rg 命令 |
