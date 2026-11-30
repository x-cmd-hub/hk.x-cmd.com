---
url: /mod/zig.md
---
# x zig

zig 命令增強


::: tip
運行 `x zig help` 可以獲取 zig 原生命令的 help
:::


## Examples

初始化 C 編譯

```sh
x zig initcc
```

列出可用的 zig 包

```sh
x zig pm la
```

將 build.zig.zon 文件轉為 YAML 格式輸出

```sh
< build.zig.zon  x zig zon toyml
```

將 Zig 代碼重新格式化為規範形式

```sh
x zig fmt path/to/file.zig
```

編譯當前目錄下的項目

```sh
x zig build
```
## 以 v0.12 為設計目標



本模組以 v0.12 版本為設計目標，並放棄對之前版本的支持。主要出於以下原因:


- 在我們的實際使用中（主要用於 lua 以及 luarocks 編譯安裝第三方庫的場景），v0.12 版本將會解決一些 v0.11 在 macos 上編譯失敗的情況。
- 注意到，zig v0.11 與 v0.12 在子命令上存在接口差異。考慮到 zig 還在快速迭代當中，且當前的 zig 用户應該也會快速遷移到 v0.12 上，我們果斷以 v0.12 為設計目標。
- 我們發現不少 zig 項目都直接採用 zig master 版本，而不是穩定的版本。
- zig 0.12 本身有很多新特性，詳情請看 [zig pkg](/pkg/zig.md)



值得注意的是，雖然模組以 v0.12 為設計目標，但 x-cmd/pkg 仍然提供 v0.11 的下載安裝，用户可正常使用:


```sh
x env use zig=v0.11.0
zig run hi.zig          # 正常使用即可
```



## 目標及當前情況



本模組還處於早期開發階段，目前採用了 x-cmd 庫對 zig 進行以下三個方面的增強:


- zig 代碼可以快速部署並執行:
  - 用户只需要 `x hi.zig` 即可實現 zig 文件的運行
  - 對於 hub 的用户，可以直接使用 `x {username}:hi.zig` 運行存放在 hub 上的 zig 文件。關於 hub，請參考 [hub](https://hub.x-cmd.com)
- 採用 zig 模擬 cc 環境: `x zig initcc`
- zig 命令可視化增強:
  - `x zig zen`
  - `x zig target`



未來隨着我們對 zig 的理解加深，我們會繼續增強 zig 的功能，為 zig 開發者提供更好的 zig 開發體驗。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | 查找常用的 zig 包 |
| [x zig zon](#x-zig-zon) | 將 build.zig.zon 文件轉為 JSON/YAML 格式輸出 |
| [x zig target](#x-zig-target) | 列出可用的編譯目標 |
| [x zig initcc](#x-zig-initcc) | 初始化 C 編譯 |
| [x zig zen](#x-zig-zen) | 打印 Zig 的 Zen 並退出 |
| [x zig help](#x-zig-help) | 打印 zig 原生命令的 help |
| [x zig build](#x-zig-build) | 從Build.zip文件中生成項目 |
| [x zig fetch](#x-zig-fetch) | 將包複製到全局緩存並打印其哈希值 |
| [x zig init](#x-zig-init) | 在當前目錄初始化一個 Zig 包 |
| [x zig build-exe](#x-zig-build-exe) | 從源文件或對象文件創建可執行文件 |
| [x zig build-lib](#x-zig-build-lib) | 從源文件或對象文件創建庫 |
| [x zig build-obj](#x-zig-build-obj) | 從源文件或對象文件創建對象 |
| [x zig test](#x-zig-test) | 創建並運行測試生成 |
| [x zig run](#x-zig-run) | 創建可執行文件並立即運行 |
| [x zig ast-check](#x-zig-ast-check) | 在任何設置文件中查找簡單的編譯錯誤 |
| [x zig fmt](#x-zig-fmt) | 將 Zig 源重新格式化為規範形式 |
| [x zig reduce](#x-zig-reduce) | 最大限度地減少錯誤報告 |
| [x zig translate-c](#x-zig-translate-c) | 將 C 代碼轉換為 Zig 代碼 |
| [x zig ar](#x-zig-ar) | 使用 Zig 作為嵌入式存檔程序 |
| [x zig cc](#x-zig-cc) | 使用 Zig 作為 C 編譯器中的一個插件 |
| [x zig c++](#x-zig-c) | 使用 Zig 作為 C++ 編譯器的一個插件 |
| [x zig dlltool](#x-zig-dlltool) | 在 dlltool.exe 中使用 Zig 作為下拉菜單 |
| [x zig lib](#x-zig-lib) | 使用 Zig 作為 lib.exe 中的一個 drop |
| [x zig ranlib](#x-zig-ranlib) | 使用 Zig 作為 ranlib 中的一個 drop |
| [x zig objcopy](#x-zig-objcopy) | 使用 Zig 作為放置對象 |
| [x zig rc](#x-zig-rc) | 使用 Zig 作為嵌入式 rc.exe |
| [x zig env](#x-zig-env) | 打印 lib 路徑、std 路徑、緩存目錄和版本 |
| [x zig std](#x-zig-std) | 在瀏覽器中查看標準庫文檔 |
| [x zig libc](#x-zig-libc) | 顯示本機 libc 路徑文件或驗證一個 |
| [x zig version](#x-zig-version) | 打印版本號並退出 |


### x zig pm

查找常用的 zig 包


- **Examples**:

列出可用的 zig 包

```sh
x zig pm la
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | 列出可用的包 |
| [x zig pm ls](#x-zig-pm-ls) | 查看本地 build.zig.zon 文件的信息 |
| [x zig pm info](#x-zig-pm-info) | 查看指定包的信息 |
| [x zig pm lsv](#x-zig-pm-lsv) | 列出指定包的版本信息 |


### x zig pm la

列出可用的包


- **Usage**:

```sh
x zig pm la [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | 以 JSON 格式輸出 |
| `-c`, `--csv` | 以 CSV 格式輸出 |
| `--app` | 交互式查看所有可用的包 |


### x zig pm ls

查看本地 build.zig.zon 文件的信息


- **Usage**:

```sh
x zig pm ls
```

### x zig pm info

查看指定包的信息


- **Usage**:

```sh
x zig pm info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 包的名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | 以 JSON 格式輸出 |
| `-y`, `--yml` | 以 YAML 格式輸出 |


### x zig pm lsv

列出指定包的版本信息


- **Usage**:

```sh
x zig pm lsv
```

### x zig zon

將 build.zig.zon 文件轉為 JSON/YAML 格式輸出


- **Examples**:

將 build.zig.zon 文件轉為 YAML 格式輸出

```sh
< build.zig.zon  x zig zon toyml
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | 轉換成 JSON 格式 |
| [x zig zon toyml](#x-zig-zon-toyml) | 轉換成 YAML 格式 |


### x zig zon tojson

轉換成 JSON 格式


- **Usage**:

```sh
x zig zon tojson
```

### x zig zon toyml

轉換成 YAML 格式


- **Usage**:

```sh
x zig zon toyml
```

### x zig target

列出可用的編譯目標


- **Usage**:

```sh
x zig target|targets [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--nv` | 使用交互式 UI 查看 |
| `--json` | 以 JSON 格式輸出 |
| `--yml` | 以 YML 格式輸出 |


### x zig initcc

初始化 C 編譯


- **Usage**:

```sh
x zig initcc
```

### x zig zen

打印 Zig 的 Zen 並退出


- **Usage**:

```sh
x zig zen
```

### x zig help

打印 zig 原生命令的 help


- **Usage**:

```sh
x zig help
```

### x zig build

從Build.zip文件中生成項目


- **Usage**:

```sh
x zig build
```

### x zig fetch

將包複製到全局緩存並打印其哈希值


- **Usage**:

```sh
x zig fetch|f
```

### x zig init

在當前目錄初始化一個 Zig 包


- **Usage**:

```sh
x zig init
```

### x zig build-exe

從源文件或對象文件創建可執行文件


- **Usage**:

```sh
x zig build-exe
```

### x zig build-lib

從源文件或對象文件創建庫


- **Usage**:

```sh
x zig build-lib
```

### x zig build-obj

從源文件或對象文件創建對象


- **Usage**:

```sh
x zig build-obj
```

### x zig test

創建並運行測試生成


- **Usage**:

```sh
x zig test
```

### x zig run

創建可執行文件並立即運行


- **Usage**:

```sh
x zig run
```

### x zig ast-check

在任何設置文件中查找簡單的編譯錯誤


- **Usage**:

```sh
x zig ast-check
```

### x zig fmt

將 Zig 源重新格式化為規範形式


- **Usage**:

```sh
x zig fmt
```

### x zig reduce

最大限度地減少錯誤報告


- **Usage**:

```sh
x zig reduce
```

### x zig translate-c

將 C 代碼轉換為 Zig 代碼


- **Usage**:

```sh
x zig translate-c
```

### x zig ar

使用 Zig 作為嵌入式存檔程序


- **Usage**:

```sh
x zig ar
```

### x zig cc

使用 Zig 作為 C 編譯器中的一個插件


- **Usage**:

```sh
x zig cc
```

### x zig c++

使用 Zig 作為 C++ 編譯器的一個插件


- **Usage**:

```sh
x zig c++
```

### x zig dlltool

在 dlltool.exe 中使用 Zig 作為下拉菜單


- **Usage**:

```sh
x zig dlltool
```

### x zig lib

使用 Zig 作為 lib.exe 中的一個 drop


- **Usage**:

```sh
x zig lib
```

### x zig ranlib

使用 Zig 作為 ranlib 中的一個 drop


- **Usage**:

```sh
x zig ranlib
```

### x zig objcopy

使用 Zig 作為放置對象


- **Usage**:

```sh
x zig objcopy
```

### x zig rc

使用 Zig 作為嵌入式 rc.exe


- **Usage**:

```sh
x zig rc
```

### x zig env

打印 lib 路徑、std 路徑、緩存目錄和版本


- **Usage**:

```sh
x zig env
```

### x zig std

在瀏覽器中查看標準庫文檔


- **Usage**:

```sh
x zig std
```

### x zig libc

顯示本機 libc 路徑文件或驗證一個


- **Usage**:

```sh
x zig libc
```

### x zig version

打印版本號並退出


- **Usage**:

```sh
x zig version
```