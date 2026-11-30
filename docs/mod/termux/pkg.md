---
url: /mod/termux/pkg.md
---
# x termux pkg

Termux pkg 命令的增強版

## Examples

交互式搜索並選擇需要安裝的應用，等同於 x termux pkg --fz 命令

```sh
x termux pkg
```

使用 termux pkg 安裝 vim

```sh
x termux pkg install vim
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | 管理並切換軟件源；等同於 termux-change-repo 命令 |
| [x termux pkg snap](#x-termux-pkg-snap) | 在 Termux 中自動安裝缺失的工具包並執行目標命令，適合臨時調用未預裝命令的場景，免去手動安裝步驟。 |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | 從 apt 緩存中刪除所有過時的軟件包 |
| [x termux pkg clean](#x-termux-pkg-clean) | 清空 apt 緩存中的所有軟件包 |
| [x termux pkg files](#x-termux-pkg-files) | 顯示軟件包安裝的所有文件 |
| [x termux pkg install](#x-termux-pkg-install) | 安裝指定的軟件包 |
| [x termux pkg list-all](#x-termux-pkg-list-all) | 列出倉庫中所有可用軟件包 |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | 列出已安裝的軟件包 |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | 重新安裝已安裝的軟件包，並更新為最新版本 |
| [x termux pkg search](#x-termux-pkg-search) | 根據查詢條件搜索軟件包，例如名稱或描述 |
| [x termux pkg show](#x-termux-pkg-show) | 顯示基本元信息，如依賴關係 |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | 卸載指定的軟件包，保留配置文件 |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | 將所有已安裝的軟件包升級到最新版本 |
| [x termux pkg update](#x-termux-pkg-update) | 從配置的倉庫中更新 apt 資料庫 |
| [x termux pkg help](#x-termux-pkg-help) | 打印 pkg 命令的幫助信息 |


### x termux pkg mirror

管理並切換軟件源；等同於 termux-change-repo 命令


- **Usage**:

```sh
x termux pkg mirror
```

### x termux pkg snap

在 Termux 中自動安裝缺失的工具包並執行目標命令，適合臨時調用未預裝命令的場景，免去手動安裝步驟。


- **Usage**:

```sh
x termux pkg snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標命令 |


### x termux pkg autoclean

從 apt 緩存中刪除所有過時的軟件包


- **Usage**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

清空 apt 緩存中的所有軟件包


- **Usage**:

```sh
x termux pkg clean
```

### x termux pkg files

顯示軟件包安裝的所有文件


- **Usage**:

```sh
x termux pkg files <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包 |


### x termux pkg install

安裝指定的軟件包


- **Usage**:

```sh
x termux pkg install|i <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包 |


### x termux pkg list-all

列出倉庫中所有可用軟件包


- **Usage**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

列出已安裝的軟件包


- **Usage**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

重新安裝已安裝的軟件包，並更新為最新版本


- **Usage**:

```sh
x termux pkg reinstall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包 |


### x termux pkg search

根據查詢條件搜索軟件包，例如名稱或描述


- **Usage**:

```sh
x termux pkg search <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 查詢條件 |


### x termux pkg show

顯示基本元信息，如依賴關係


- **Usage**:

```sh
x termux pkg show <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包 |


### x termux pkg uninstall

卸載指定的軟件包，保留配置文件


- **Usage**:

```sh
x termux pkg uninstall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包 |


### x termux pkg upgrade

將所有已安裝的軟件包升級到最新版本


- **Usage**:

```sh
x termux pkg upgrade
```

### x termux pkg update

從配置的倉庫中更新 apt 資料庫


- **Usage**:

```sh
x termux pkg update
```

### x termux pkg help

打印 pkg 命令的幫助信息


- **Usage**:

```sh
x termux pkg help
```