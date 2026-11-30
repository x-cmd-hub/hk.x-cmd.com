---
url: /mod/fish.md
---
# x fish

fish（Friendly Interactive Shell）是一個智能且用户友好的命令列 shell。

本模組主要提供在 fish 上調用 x-cmd 工具集的支持；並增加搜索 fishshell.com 官網、免安裝直接使用(TODO)、LLM 生成 fish 命令等功能。

## Examples

搜索在 fishshell.com 官網 上關於 alias 的內容，並顯示搜索結果

```sh
x fish : alias
```

修改 $HOME/.config/fish/config.fish 文件，向 fish 環境引入 x-cmd 工具集；完成後，用户可在 fish 中使用 x-cmd 工具集 （ x 命令，c 命令，@gpt, 逗號命令 等等 ）

```sh
x fish setup
```

## Usage

```sh
x fish [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `fish` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | 將 x-cmd 注入 fish 環境 |
| [x fish ddgo](#x-fish-ddgo) | 在 fishshell.com 網站搜索相關信息 |


### x fish setup

將 x-cmd 注入 fish 環境


- **Usage**:

```sh
x fish setup|--setup
```

### x fish ddgo

在 fishshell.com 網站搜索相關信息


- **Usage**:

```sh
x fish ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 內容 |
