---
url: /mod/pixi.md
---
# x pixi

Pixi 是一款基於 conda 生態系統的跨平台、多語言包管理器和工作流工具 (官網: https://prefix.dev/)。

本模組優先執行當前環境可用的 pixi, 如果沒有, 則會自動調用 `x pixi --install` 進行安裝激活.

本模組旨在提升 Pixi 的用户體驗，例如通過使用 Codeberg 的 Pixi 鏡像加速中國地區用户的下載速度。

此外，還提供 `la` 命令用於交互式搜索和預覽可安裝的 Pixi 包，以及 `use`/`unuse` 等 x-cmd 風格命令來管理當前用户環境下的全局軟件包。

## Examples

在用户環境中安裝 fish 和 jq，等同於 `pixi global install fish jq`

```sh
x pixi use fish jq
```

查看在用户環境中安裝的軟件包及其依賴

```sh
x pixi use ls
```

使用交互式 APP 搜索所有可用的軟件包

```sh
x pixi
```

使用 pixi 在全局安裝 yq 命令

```sh
x pixi g install yq
```

在當前用户環境中激活 pixi; 新啓動的 shell 會自動加載 pixi 的環境變量,

```sh
x pixi --activate
```

在當前用户環境中取消激活 pixi; 新啓動的 shell 將不會自動加載 pixi 的環境變量

```sh
x pixi --deactivate
```

顯式安裝 pixi（默認安裝 latest 版本）

```sh
x pixi --upgrade
```

下載 pixi（默認安裝 latest 版本）, 並在當前用户環境中激活. 注意, 一般用户不需要顯式調用這個函數, `x pixi` 使用時會按需調用這個函數.

```sh
x pixi --install
```
## 介紹



`x pixi` 模組是由 x-cmd 團隊使用 posix shell 實現的 pixi 命令增強工具。它能優化 pixi 命令的安裝和使用體驗，具體如下：
1. 提供帶有 advise 的自動補全功能。對於中國區用户，我們還提供了漢化版的 advise。
2. 對於中國區用户，考慮到訪問 Github 的網絡問題，我們藉助 Codeberg 上的鏡像來幫助用户快速下載安裝 pixi。
3. 提供文檔搜索功能。支持從命令列上搜索 pixi.sh 網站的文檔內容，以便用户能快速獲取所需的 pixi 命令文檔。
4. 提供 `la` 命令。在交互環境中，它用 `fzf` 作為交互框架，能幫用户快速查找所需的軟件和查看軟件的信息。



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi) 是 [prefix-dev 團隊](https://github.com/prefix-dev) 用 Rust 開發的軟件包和工作流管理工具。它能下載安裝各種軟件工具（如 python, git, vim ,jq 等），能管理項目的環境、依賴項、任務等。



它建立在 conda 生態系統基礎之上，兼容 conda 和 PyPI 生態。相比於 conda，pixi 整體編譯為單個可執行文件，依賴解析和軟件包安裝速度更快，內存佔用更低，項目管理功能更加全面，非常適合追求輕量、高效的 Conda 用户。

## Usage

```sh
x pixi [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `pixi` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pixi unuse](/mod/pixi/unuse.md) | 在用户環境卸載軟件包，等同於 `x pixi use rm`, 或者 `pixi global unstall` |
| [x pixi use](/mod/pixi/use.md) | 管理用户環境中的軟件包. 默認等同於 `x pixi use add <pkg> [pkg...]` `pixi global install <pkg> [pkg...]` |
| [x pixi --install](/mod/pixi/--install.md) | 安裝指定版本的 pixi |
| [x pixi --uninstall](/mod/pixi/--uninstall.md) | 卸載 pixi 並清除相關數據（HOME 目錄下的 .pixi 目錄） |
| [x pixi --activate](/mod/pixi/--activate.md) | 激活 pixi, 使全局安裝的軟件可以直接運行 |
| [x pixi --deactivate](/mod/pixi/--deactivate.md) | 取消激活 pixi, 新啓動的 shell 將不會自動加載 pixi 的環境變量(例如 PATH); 因此 pixi 全局安裝的軟件將不能直接運行 |
| [x pixi --upgrade](/mod/pixi/--upgrade.md) | 更新 pixi 到最新版本 |
| [x pixi la](/mod/pixi/la.md) | 列出 pixi 支持的包 |
| [x pixi ddgo](/mod/pixi/ddgo.md) | 在 pixi.sh 網站中搜索指定內容 |
| [x pixi --](/mod/pixi/--.md) | 直接運行 pixi 命令 |
