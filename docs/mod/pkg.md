---
url: /mod/pkg.md
---
# x pkg

管理所有通過 x 安裝的包，包括軟件、插件和語言。支持搜索、安裝部署、鏈接、環境變量引導啓動和垃圾回收等操作。

## Examples

安裝部署默認版本的 node

```sh
x pkg add node
```

列出 node 所有可供下載的版本

```sh
x pkg ls -a node
```

將 v20.11.1 版本的 node 的 shim 可執行文件軟鏈接到 pkg 的公共 bin 目錄，從而在全局環境中啓用 node

```sh
x pkg link node v20.11.1
```

刪除指定 pkg 包

```sh
x pkg gc node
```

更新 pkg 資源包信息

```sh
x pkg update
```

查看 node 默認版本的 sociality

```sh
x pkg sociality get node
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg try](/mod/pkg/try.md) | 將指定包設置在當前 shell 會話環境中嘗試使用 |
| [x pkg untry](/mod/pkg/untry.md) | 取消當前 shell 會話環境中正在嘗試使用的包 |
| [x pkg use](/mod/pkg/use.md) | 將指定包設置到全局環境使用 |
| [x pkg unuse](/mod/pkg/unuse.md) | 移除指定包已經 use link 的環境 |
| [x pkg upgrade](/mod/pkg/upgrade.md) | 升級全局環境中設置的指定包的版本，默認升級到 'default' 版本 |
| [x pkg add](/mod/pkg/add.md) | 安裝部署指定 package |
| [x pkg sociality](/mod/pkg/sociality.md) | 設置指定 pkg 包的環境配置模式（sociality） |
| [x pkg link](/mod/pkg/link.md) | 將包的 shim 可執行文件軟鏈接到 pkg 的公共 bin 目錄（該目錄已在全局 PATH 中），全局持久啓用該包 |
| [x pkg path](/mod/pkg/path.md) | 將包的 bin 目錄路徑加入當前環境的 PATH，僅在當前 shell 會話中啓用該包 |
| [x pkg boot](/mod/pkg/boot.md) | 為包設置必要的環境變量。例如 java 的 JAVA_HOME |
| [x pkg unboot](/mod/pkg/unboot.md) | 清除 pkg 模組為包設置的環境變量 |
| [x pkg gc](/mod/pkg/gc.md) | 儘量回收 pkg 包 |
| [x pkg update](/mod/pkg/update.md) | 更新所有 pkg 包的元數據配置文件 |
| [x pkg info](/mod/pkg/info.md) | 查看 pkg 包信息 |
| [x pkg which](/mod/pkg/which.md) | 查看 bin 文件路徑 |
| [x pkg default_version](/mod/pkg/default_version.md) | 搜索應用默認版本 |
| [x pkg ls](/mod/pkg/ls.md) | 列出所有已下載軟件 |
| [x pkg ll](/mod/pkg/ll.md) | 列出元數據中所有可用的包 |
| [x pkg xbin](/mod/pkg/xbin.md) | 為包生成包裝函數並顯示其 bin 文件路徑 |
