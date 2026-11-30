---
url: /mod/luarocks.md
---
# x luarocks

luarocks 的增強模組


::: tip
運行 `x luarocks help` 可以獲取 luarocks 原生命令的 help
:::


## Examples

安裝 lua-cjson 模組

```sh
x luarocks i lua-cjson
```

卸載 lua-cjson 模組

```sh
x luarocks remove lua-cjson
```

使用 luarocks.cn 服務器加速訪問 https://luarocks.org 的速度

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## 介紹



`x luarocks` 是 luarocks 命令的增強模組。該模組主要用於簡化 luarocks 的安裝配置，優化 luarocks 的使用體驗。



## x luarocks 模組使用的 luarocks 版本



`x luarocks` 默認調用的是用户當前正在使用的 luarocks。如果用户的環境中沒有 luarocks，`x luarocks` 模組將會安裝並調用 [x-cmd pkg 體系提供的 luarocks](https://x-cmd.com/pkg/luarocks)，即 3.11.0 版本的 luarocks。



x-cmd pkg 體系提供的 luarocks 默認使用的是 x-cmd pkg 體系提供的 5.4.6 lua，用户可以調整 luarocks 的相應配置來選擇使用其他版本的 lua。

在 **Windows 平台**上，x-cmd pkg 體系提供的 luarocks 為 LuaRocks 官方預編譯的 luarocks;

在 **Linux 平台** 和 **MacOs 平台** 上，x-cmd pkg 體系是下載 LuaRocks 官方源碼並使用 [cosmo 提供的 make](https://x-cmd.com/mod/cosmo) 來編譯安裝 luarocks。



## 對 luarocks instll 功能依賴 gcc、unzip 等工具的處理



`x luarocks install` 默認調用的是用户當前正在使用的 gcc、unzip 等工具。如果用户的環境中沒有，我們提供 `x lua ensurecc` + `x cosmo use unzip` 作為備用方案，該方案無需 **root 權限** 即可幫用户快速搭建好環境，並且該方案能在 **Windows 平台**、**Linux 平台** 和 **MacOs 平台** 上。

有關 `x lua ensurecc` 和 `x cosmo use unzip` 的詳細信息請移步到 [x-cmd mod](https://x-cmd.com/mod/)查看。

## Usage

```sh
x luarocks [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `luarocks` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | 在瀏覽器上查看 luarocks 或 Lua 模組的信息 |
| [x luarocks install](#x-luarocks-install) | 安裝 Lua 模組 |
| [x luarocks proxy](#x-luarocks-proxy) | 顯示或更改 luarocks 當前使用的代理 |
| [x luarocks admin](#x-luarocks-admin) | 使用 luarocks-admin 管理 LuaRocks 存儲庫 |
| [x luarocks help](#x-luarocks-help) | 顯示命令的幫助信息。 |
| [x luarocks completion](#x-luarocks-completion) | 輸出一個 shell 自動補全腳本。 |
| [x luarocks build](#x-luarocks-build) | 構建/編譯一個 rock。 |
| [x luarocks config](#x-luarocks-config) | 查詢 LuaRocks 配置的信息。 |
| [x luarocks doc](#x-luarocks-doc) | 顯示已安裝 rock 的文檔。 |
| [x luarocks download](#x-luarocks-download) | 從 rocks 服務器下載特定的 rock 文件。 |
| [x luarocks init](#x-luarocks-init) | 使用 LuaRocks 初始化 Lua 項目的目錄。 |
| [x luarocks lint](#x-luarocks-lint) | 檢查 rockspec 的語法。 |
| [x luarocks list](#x-luarocks-list) | 列出當前已安裝的 rock。 |
| [x luarocks make](#x-luarocks-make) | 使用 rockspec 編譯當前目錄中的包。 |
| [x luarocks new_version](#x-luarocks-new-version) | 為 rock 的新版本自動生成一個 rockspec。 |
| [x luarocks pack](#x-luarocks-pack) | 創建一個 rock，打包源碼或二進制文件。 |
| [x luarocks path](#x-luarocks-path) | 返回當前配置的包路徑。 |
| [x luarocks purge](#x-luarocks-purge) | 從樹中刪除所有已安裝的 rock。 |
| [x luarocks remove](#x-luarocks-remove) | 卸載一個 rock。 |
| [x luarocks search](#x-luarocks-search) | 查詢 LuaRocks 服務器。 |
| [x luarocks show](#x-luarocks-show) | 顯示已安裝 rock 的信息。 |
| [x luarocks test](#x-luarocks-test) | 運行當前目錄中的測試套件。 |
| [x luarocks unpack](#x-luarocks-unpack) | 解包一個 rock 的內容。 |
| [x luarocks upload](#x-luarocks-upload) | 將 rockspec 上傳到公共 rocks 存儲庫。 |
| [x luarocks which](#x-luarocks-which) | 告訴給定模組名稱對應的文件。 |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | 為 rockspec 文件編寫模板。 |


### x luarocks open

在瀏覽器上查看 luarocks 或 Lua 模組的信息


- **Usage**:

```sh
x luarocks open [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--home` | 查看 luarocks 的官方主頁 |
| `--gh` | 查看 luarocks 的 github 倉庫 |
| `--search` | 在 luarocks 中搜索 Lua 模組 |


### x luarocks install

安裝 Lua 模組


- **Usage**:

```sh
x luarocks install|i <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Lua 模組 |


### x luarocks proxy

顯示或更改 luarocks 當前使用的代理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | 列出 luarocks 使用的代理 |
| [x luarocks proxy use](#x-luarocks-proxy-use) | 設置 luarocks 使用的代理 |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | 取消設置 luarocks 使用的代理 |
| [x luarocks proxy try](#x-luarocks-proxy-try) | 設置僅對當前 Shell 有效的代理 |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | 取消設置僅對當前 Shell 有效的代理 |


### x luarocks proxy ls

列出 luarocks 使用的代理


- **Usage**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

設置 luarocks 使用的代理


- **Usage**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

取消設置 luarocks 使用的代理


- **Usage**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

取消設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

使用 luarocks-admin 管理 LuaRocks 存儲庫


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | 顯示命令的幫助信息。 |
| [x luarocks admin completion](#x-luarocks-admin-completion) | 輸出一個 shell 自動補全腳本。 |
| [x luarocks admin add](#x-luarocks-admin-add) | 將 rock 或 rockspec 添加到 rocks 服務器。 |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | 為存儲庫編譯清單文件。 |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | 刷新遠程 rocks 服務器的本地緩存。 |
| [x luarocks admin remove](#x-luarocks-admin-remove) | 從 rocks 服務器中刪除 rock 或 rockspec。 |


### x luarocks admin help

顯示命令的幫助信息。


- **Usage**:

```sh
x luarocks admin help
```

### x luarocks admin completion

輸出一個 shell 自動補全腳本。


- **Usage**:

```sh
x luarocks admin completion
```

### x luarocks admin add

將 rock 或 rockspec 添加到 rocks 服務器。


- **Usage**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

為存儲庫編譯清單文件。


- **Usage**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

刷新遠程 rocks 服務器的本地緩存。


- **Usage**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

從 rocks 服務器中刪除 rock 或 rockspec。


- **Usage**:

```sh
x luarocks admin remove
```

### x luarocks help

顯示命令的幫助信息。


- **Usage**:

```sh
x luarocks help
```

### x luarocks completion

輸出一個 shell 自動補全腳本。


- **Usage**:

```sh
x luarocks completion
```

### x luarocks build

構建/編譯一個 rock。


- **Usage**:

```sh
x luarocks build
```

### x luarocks config

查詢 LuaRocks 配置的信息。


- **Usage**:

```sh
x luarocks config
```

### x luarocks doc

顯示已安裝 rock 的文檔。


- **Usage**:

```sh
x luarocks doc
```

### x luarocks download

從 rocks 服務器下載特定的 rock 文件。


- **Usage**:

```sh
x luarocks download
```

### x luarocks init

使用 LuaRocks 初始化 Lua 項目的目錄。


- **Usage**:

```sh
x luarocks init
```

### x luarocks lint

檢查 rockspec 的語法。


- **Usage**:

```sh
x luarocks lint
```

### x luarocks list

列出當前已安裝的 rock。


- **Usage**:

```sh
x luarocks list
```

### x luarocks make

使用 rockspec 編譯當前目錄中的包。


- **Usage**:

```sh
x luarocks make
```

### x luarocks new_version

為 rock 的新版本自動生成一個 rockspec。


- **Usage**:

```sh
x luarocks new_version
```

### x luarocks pack

創建一個 rock，打包源碼或二進制文件。


- **Usage**:

```sh
x luarocks pack
```

### x luarocks path

返回當前配置的包路徑。


- **Usage**:

```sh
x luarocks path
```

### x luarocks purge

從樹中刪除所有已安裝的 rock。


- **Usage**:

```sh
x luarocks purge
```

### x luarocks remove

卸載一個 rock。


- **Usage**:

```sh
x luarocks remove
```

### x luarocks search

查詢 LuaRocks 服務器。


- **Usage**:

```sh
x luarocks search
```

### x luarocks show

顯示已安裝 rock 的信息。


- **Usage**:

```sh
x luarocks show
```

### x luarocks test

運行當前目錄中的測試套件。


- **Usage**:

```sh
x luarocks test
```

### x luarocks unpack

解包一個 rock 的內容。


- **Usage**:

```sh
x luarocks unpack
```

### x luarocks upload

將 rockspec 上傳到公共 rocks 存儲庫。


- **Usage**:

```sh
x luarocks upload
```

### x luarocks which

告訴給定模組名稱對應的文件。


- **Usage**:

```sh
x luarocks which
```

### x luarocks write_rockspec

為 rockspec 文件編寫模板。


- **Usage**:

```sh
x luarocks write_rockspec
```