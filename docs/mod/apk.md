---
url: /mod/apk.md
---
# x apk

Alpine Package Keeper (apk) 命令增強工具。

提供交互式 UI、鏡像源管理、代理設置、漏洞掃描等功能。

## Examples

使用交互式 APP 搜索所有可用的軟件包

```sh
x apk
```

設置 apk 鏡像源為清華大學鏡像源（TUNA）

```sh
x apk mirror set tuna
```

列出當前可用的鏡像源

```sh
x apk mirror ls
```

使用 apk 安裝 curl

```sh
x apk install curl
```

使用 OSV-Scanner 檢查已安裝軟件包依賴項中的現有漏洞

```sh
x apk osv
```

更新可用軟件包列表

```sh
x apk update
```

## Usage

```sh
x apk [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `apk` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apk osv](/mod/apk/osv.md) | 使用 OSV-Scanner 檢查已安裝軟件包依賴項中的現有漏洞 |
| [x apk mirror](/mod/apk/mirror.md) | 設置 apk 的鏡像源 |
| [x apk proxy](/mod/apk/proxy.md) | 顯示或更改 apk 當前使用的代理 |
| [x apk install](/mod/apk/install.md) | 安裝軟件工具（交互環境下默認使用交互式 APP） |
| [x apk fz](/mod/apk/fz.md) | 使用 fzf 作為交互式 UI 來選擇需要安裝的應用 |
| [x apk ls](/mod/apk/ls.md) | 列出已安裝軟件 |
| [x apk la](/mod/apk/la.md) | 列出可安裝的軟件 |
