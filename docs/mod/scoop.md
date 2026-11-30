---
url: /mod/scoop.md
---
# x scoop

基於 scoop 的增強模組，提供自動下載、高效搜索、鏡像加速和命令補全等功能，實現與 shell 的無縫集成

## Examples

列出已安裝的軟件

```sh
x scoop ls/list
```

啓用 aria2，使用多線程下載軟件包

```sh
x scoop aria2 enable
```

查看 Telegram 的詳細信息

```sh
x scoop info telegram --verbose
```

不使用本地緩存，從遠程源重新下載最新的 telegram

```sh
x scoop install telegram --no-cache
```

查看當前使可用的 bucket

```sh
x scoop bucket list
```

添加已知 bucket

```sh
x scoop bucket add <bucket>
```

添加第三方 bucket

```sh
x scoop bucket add <name> <repo>
```

使用第三方 bucket 下載

```sh
x scoop install <bucket name>/<app_name>
```

使用原生代理命令

```sh
x scoop config proxy 127.0.0.0:8888
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x scoop qs](/mod/scoop/qs.md) | 使用 scoop-search 快速搜索可用的應用程序 |
| [x scoop aria2](/mod/scoop/aria2.md) | 啓用/禁用 aria2 |
| [x scoop config](/mod/scoop/config.md) | 獲取或設置配置值 |
| [x scoop proxy](/mod/scoop/proxy.md) | 通過 x-cmd proxy 模組使用代理 |
| [x scoop mirror](/mod/scoop/mirror.md) | 顯示或更改 Scoop 當前使用的鏡像 |
| [x scoop ls](/mod/scoop/ls.md) | 列出已安裝的應用程序 |
| [x scoop la](/mod/scoop/la.md) | 列出所有可安裝的軟件 |
| [x scoop ddgo](/mod/scoop/ddgo.md) | 使用 DuckDuckGo 在 github.com/ScoopInstaller 搜索相關的信息 |
| [x scoop ddgoai](/mod/scoop/ddgoai.md) | 使用 DuckDuckGo 和 AI 模組在 github.com/ScoopInstaller 總結篩選相關的信息 |
| [x scoop --](/mod/scoop/--.md) | 執行 scoop 原生命令 |
