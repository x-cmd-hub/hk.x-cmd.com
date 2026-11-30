---
url: /mod/tldr.md
---
# x tldr

內容來源於 [tldr-pages](https://github.com/tldr-pages/tldr) 項目。不同於 help 文檔，該模組提供的內容是命令中最常見的幾項使用實例（用法）和説明。


::: tip
NO_COLOR、___X_CMD_TLDR_NO_BACKGROUND、___X_CMD_TLDR_ENABLE_COLOR 變量會影響 tldr 文檔的顯示
:::

::: tip fzf app 支持以下功能快捷鍵:
`ctrl-w`: 切換預覽窗口的內容換行模式

`ctrl-r`: 更改預覽窗口的佈局
:::


## Examples

示例: 查看 git 命令的常用用法

```sh
x tldr git
```

示例: 查看 git checkout 子命令的用法

```sh
x tldr git checkout
```

示例: 使用 fzf 交互式瀏覽所有 TLDR 文檔

```sh
x tldr --fz
```

示例: 使用 tlfz 快捷命令啓動 fzf 瀏覽

```sh
x tlfz
```

示例: 設置 tldr 的首選語言為簡體中文，之後 'x tldr git' 即以中文顯示

```sh
x tldr --lang zh
```

示例: 直接顯示 python 的 TLDR 文檔內容

```sh
x tldr --cat python
```

示例: 查看 tar 命令文檔的文件路徑

```sh
x tldr --which tar
```

示例: 更新 TLDR 文檔資源包

```sh
x tldr --update
```

## Usage

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 命令名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--help`, `-h` | 展示 help 文檔 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tldr --version](/mod/tldr/--version.md) | 顯示 tldr 當前的版本 |
| [x tldr --update](/mod/tldr/--update.md) | 更新 tldr 資源文件 |
| [x tldr --ls](/mod/tldr/--ls.md) | 列出所有可能的命令和代碼示例 |
| [x tldr --lang](/mod/tldr/--lang.md) | 設置首選語言或顯示候選語言（默認為英語） |
| [x tldr --which](/mod/tldr/--which.md) | 查看命令對應的 tldr 文檔路徑 |
| [x tldr --cat](/mod/tldr/--cat.md) | 顯示命令的 tldr 文檔或編程語言的代碼示例 |
| [x tldr --app](/mod/tldr/--app.md) | 使用 app 顯示命令的 tldr 文檔 |
| [x tldr --fz](/mod/tldr/--fz.md) | 採用 fzf 搜索和顯示 TLDR |
