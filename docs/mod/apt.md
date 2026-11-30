---
url: /mod/apt.md
---
# x apt

Debian/Ubuntu apt 命令增強工具。

提供交互式 UI、鏡像源管理、代理設置、漏洞掃描等功能。

對需要 sudo 權限的命令進行包裝，確保統一使用 `x apt <subcmd>` 格式。

## Examples

使用交互式 APP 搜索所有可用的軟件包

```sh
x apt
```

設置 apt 鏡像源為清華大學鏡像源（TUNA）

```sh
x apt mirror set tuna
```

列出當前可用的鏡像源

```sh
x apt mirror ls
```

使用 apt 安裝 curl

```sh
x apt install curl
```

使用 OSV-Scanner 檢查已安裝軟件包依賴項中的現有漏洞

```sh
x apt osv
```

更新可用軟件包列表

```sh
x apt update
```

## Usage

```sh
x apt [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `apt` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apt osv](/mod/apt/osv.md) | 使用 OSV-Scanner 檢查已安裝軟件包依賴項中的現有漏洞 |
| [x apt mirror](/mod/apt/mirror.md) | 設置 apt 的鏡像源 |
| [x apt proxy](/mod/apt/proxy.md) | 顯示或更改 apt 當前使用的代理 |
| [x apt fz](/mod/apt/fz.md) | 使用 fzf 作為交互式 UI 來選擇需要安裝的應用 |
| [x apt install](/mod/apt/install.md) | 安裝軟件或應用 |
| [x apt ls](/mod/apt/ls.md) | 列出已安裝軟件 |
| [x apt la](/mod/apt/la.md) | 列出可安裝的軟件，相當於 `x apt ls -A` |
