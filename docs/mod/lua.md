---
url: /mod/lua.md
---
# x lua

用於改善 lua 開發體驗的模組，增加了開發 lua 項目需要的常用功能

## Examples

運行 lua 代碼

```sh
x lua ./hi.lua
```

初始化 lua 項目

```sh
x lua init
```

安裝 lua-cjson 模組（使用 luarocks）

```sh
x lua i lua-cjson
```

檢查 lua 代碼

```sh
x lua check ./hi.lua
```
## 介紹



`x lua` 是用於改善 lua 開發體驗的模組，適用 windows,linux,macOs 等平台，補充了開發 lua 項目需要的常用功能，如初始化 lua 項目、下載安裝 lua 擴展、檢查 lua 代碼語法格式、格式化 lua 代碼。



## x lua 調用的 lua 版本



`x lua` 默認調用的是用户當前正在使用的 lua。如果用户的環境中沒有 lua，`x lua` 模組將安裝並調用 [x-cmd pkg 體系提供的 lua](https://x-cmd.com/pkg/lua)，即由 x-cmd 團隊編譯的 5.4.6 lua 。x-cmd 團隊編譯 lua 的流程主要參考 [LuaBinaries](https://luabinaries.sourceforge.net/) 和 [Homebrew](https://brew.sh/) 的做法，力求與 lua 社區保持一致。



## x-cmd 對 LUA_PATH 和 LUA_CPATH 的考量


1. 對 `LUA_PATH` 設定了 6 層目錄，按搜索的優先級別從高到低依次為：
   - `./`: 當前執行 lua 的目錄。
   - `./lua_modules/`: 當前 lua 項目的 lua modules 存放目錄。
   - `$LUA_PATH_WS/`: lua workspace 目錄。默認值為空，有用户指定。
   - `$HOME/.luarocks/share/lua/`: luarocks 的全局 lua modules 存放目錄。
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: x-cmd lua 模組的 lua modules 存放目錄。
   - `;;`: 原 LUA_PATH 默認路徑。


2. 對 `LUA_CPATH` 設定了 5 層目錄，按搜索的優先級別從高到低依次為：
   - `./`: 當前執行 lua 的目錄。
   - `./lua_modules/`: 當前 lua 項目的 lua lib 存放目錄。
   - `$LUA_PATH_WS/`: lua workspace 目錄。默認值為空，有用户指定。
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: luarocks 的全局 lua lib 存放目錄。
   - `usr/local/lib/lua/$LUA_version/`: 系統的 lua lib 庫存放目錄。


3. 對於 `.so`、`.dll` 和 `.dylib`，我們對 `LUA_CPATH` 做了額外的處理:
   - 在 linux 平台上 lua 能查找到上述 `LUA_CPATH` 設定的 5 層目錄中的 `.so` 文件。
   - 在 MacOS 平台上 lua 能查找到上述 `LUA_CPATH` 設定的 5 層目錄中的 `.so` 和 `.dylib` 文件。
   - 在 windows 平台上 lua 能查找到上述 `LUA_CPATH` 設定的 5 層目錄中的 `.dll` 文件。



## x lua 的開發進度



x-cmd 團隊對 `x lua` 模組的開發處於初級階段，我們還在不斷的探索更好的方案。目前新增的功能實現（如初始化 lua 項目、下載安裝 lua 模組、檢查 lua 代碼語法格式）主要依賴 `x luarocks` 模組和第三方 lua 擴展。

## Usage

```sh
x lua [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | lua 腳本 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | 運行 lua 解釋器 |
| [x lua --luac](#x-lua-luac) | 編譯 lua 代碼 |
| [x lua init](#x-lua-init) | 初始化 lua 項目 |
| [x lua install](#x-lua-install) | 安裝 Lua 模組（使用 luarocks） |
| [x lua check](#x-lua-check) | 檢查 lua 代碼語法格式 |
| [x lua format](#x-lua-format) | 格式化 lua 代碼 |
| [x lua static](#x-lua-static) | 將 lua 代碼編譯為單個二進制文件 |


### x lua --exec

運行 lua 解釋器


- **Usage**:

```sh
x lua --exec|run <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua 腳本 |


### x lua --luac

編譯 lua 代碼


- **Usage**:

```sh
x lua --luac|c <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua 腳本 |


### x lua init

初始化 lua 項目


- **Usage**:

```sh
x lua init
```

### x lua install

安裝 Lua 模組（使用 luarocks）


- **Usage**:

```sh
x lua install|i <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Lua 模組 |


### x lua check

檢查 lua 代碼語法格式


- **Usage**:

```sh
x lua check <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua 腳本 |


### x lua format

格式化 lua 代碼


- **Usage**:

```sh
x lua format <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua 腳本 |


### x lua static

將 lua 代碼編譯為單個二進制文件


- **Usage**:

```sh
x lua static <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | lua 腳本 |
