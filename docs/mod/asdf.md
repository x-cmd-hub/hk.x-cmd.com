---
url: /mod/asdf.md
---
# x asdf

asdf 是一款可擴展的版本管理器，支持 Ruby、Node.js、Elixir、Erlang 等多種開發語言環境和軟件工具的安裝。


::: tip
asdf 生態依賴 git 命令，如果你的環境中缺少 git，在使用 asdf 安裝部分軟件時可能會失敗
:::

::: tip asdf 模組現已支持使用 Go 重寫的 asdf 版本，即 0.16.0 及以上版本。
相較於此前的 Bash 實現（如 0.15.0 及更早版本），新版本內部結構發生了較大變動，推薦用户閲讀官方遷移指南以確保平穩升級：https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## Examples

打開交互式 APP 搜索軟件並進行安裝

```sh
x asdf
```

在全局環境中安裝並使用 nodejs

```sh
x asdf use nodejs
```

卸載安裝的 nodejs

```sh
x asdf unuse nodejs
```

取消激活 asdf, 使 asdf 安裝的軟件不能直接運行

```sh
x asdf --deactivate
```

## Usage

```sh
x asdf [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `asdf` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x asdf --install](/mod/asdf/--install.md) | 安裝指定版本的 asdf |
| [x asdf --uninstall](/mod/asdf/--uninstall.md) | 卸載 asdf 並清除相關數據（HOME 目錄下的 .asdf 目錄） |
| [x asdf --activate](/mod/asdf/--activate.md) | 激活 asdf, 使全局安裝的軟件可以直接運行 |
| [x asdf --deactivate](/mod/asdf/--deactivate.md) | 取消激活 asdf, 新啓動的 shell 將不會自動加載 asdf 的環境變量(例如 PATH); 因此 asdf 全局安裝的軟件將不能直接運行 |
| [x asdf --upgrade](/mod/asdf/--upgrade.md) | 更新 asdf 到最新版本 |
| [x asdf ls](/mod/asdf/ls.md) | 列出已安裝軟件 |
| [x asdf lr](/mod/asdf/lr.md) | 列出可安裝的軟件 |
| [x asdf use](/mod/asdf/use.md) | 下載指定包的 plugin 、安裝指定版本，並將其設置為 global 版本。(增強功能，相當於 plugin add + install + set --home) |
| [x asdf unuse](/mod/asdf/unuse.md) | 卸載指定包並移除其 plugin。(相當於 plugin remove ) |
| [x asdf ddgo](/mod/asdf/ddgo.md) | 使用 DuckDuckGo 搜索 asdf github 倉庫的軟件相關的信息 |
| [x asdf ddgoai](/mod/asdf/ddgoai.md) | 使用 DuckDuckGo 和 AI 模組總結篩選 asdf 軟件的相關內容列表 |
| [x asdf --](/mod/asdf/--.md) | 直接運行 asdf 命令 |
