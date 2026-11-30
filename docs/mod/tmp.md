---
url: /mod/tmp.md
---
# x tmp

臨時文件和目錄管理工具，提供跨平台的臨時文件操作。

支持獲取臨時路徑、創建臨時文件/目錄、設置臨時根目錄等功能。

自動識別系統臨時目錄（$TMPDIR），保證跨平台兼容性。


::: tip 默認使用系統 $TMPDIR 環境變量作為臨時目錄。
可通過 `x tmp root set <path>` 設置自定義臨時根目錄。

使用 `x tmp root` 或 `x tmp root get` 查看當前設置。



**開發者注意**：帶 `_` 後綴的子命令（path_, mkdir_, mkfile_, root_）為內部高效版本，

執行後結果存入 `x_` 變量而非輸出到 stdout，適合在腳本中複用。

這些子命令不提供 help 和補全支持，以減少開銷。
:::


## Examples

示例: 獲取系統臨時目錄路徑

```sh
x tmp path
```

示例: 獲取指定子路徑的完整臨時路徑

```sh
x tmp path myapp/logs
```

示例: 查看當前臨時根目錄（默認 get）

```sh
x tmp root
```

示例: 獲取當前臨時根目錄

```sh
x tmp root get
```

示例: 設置自定義臨時根目錄

```sh
x tmp root set /var/tmp
```

示例: 在臨時目錄創建子目錄

```sh
x tmp mkdir mydir
```

示例: 創建帶隨機後綴的臨時目錄

```sh
x tmp mkdir --prefix myapp
```

示例: 在臨時目錄創建空文件

```sh
x tmp mkfile myfile.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tmp path](/mod/tmp/path.md) | 獲取臨時目錄路徑，可指定子路徑 |
| [x tmp mkfile](/mod/tmp/mkfile.md) | 在臨時目錄創建空文件 |
| [x tmp mkdir](/mod/tmp/mkdir.md) | 創建臨時子目錄，支持 --prefix 創建隨機目錄 |
| [x tmp root](/mod/tmp/root.md) | 臨時根目錄管理（默認 get） |
