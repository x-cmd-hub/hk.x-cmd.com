---
url: /mod/pkgx.md
---
# x pkgx

pkgx 是一個獨立、輕量的通用工具運行器 (Universal Tool Runner)，能幫助開發者在無需預先安裝、配置的情況下，直接獲取並運行任意開源工具。

它旨在解決開發環境的“版本”和“即時可用性”問題，其官網為 https://pkgx.dev/

## Examples

用交互式 APP 搜索所有可用的軟件包，相當於 `x pkgx ls`

```sh
x pkgx
```

在不向系統安裝或註冊軟件也不修改 PATH 的情況下，使用 bun 軟件

```sh
x pkgx bun --eval 'console.log("hello world")'
```

在當前執行環境中添加 fzf，以便能直接執行 fzf 命令

```sh
eval "$(x pkgx +fzf)"
```

相當於 'pkgx --help' 命令

```sh
x pkgx -- --help
```

## Usage

```sh
x pkgx [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `pkgx` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkgx --install](/mod/pkgx/--install.md) | 安裝指定版本的 pkgx |
| [x pkgx --uninstall](/mod/pkgx/--uninstall.md) | 卸載 pkgx |
| [x pkgx --activate](/mod/pkgx/--activate.md) | 激活 pkgx |
| [x pkgx --deactivate](/mod/pkgx/--deactivate.md) | 取消激活 pkgx |
| [x pkgx --upgrade](/mod/pkgx/--upgrade.md) | 更新 pkgx 到最新版本 |
| [x pkgx ddgo](/mod/pkgx/ddgo.md) | 在 docs.pkgx.sh 網站中搜索指定內容 |
| [x pkgx ls](/mod/pkgx/ls.md) | 列出 pkgx 支持的包 |
| [x pkgx --](/mod/pkgx/--.md) | 直接運行 pkgx 命令 |
