---
url: /mod/dnf.md
---
# x dnf

dnf 命令增強

## Examples

使用交互式 APP 搜索所有可用的軟件包

```sh
x dnf
```

設置 dnf 的鏡像源為阿里雲鏡像站

```sh
x dnf mirror set ali
```

列出當前可用的鏡像源

```sh
x dnf mirror ls
```

使用 dnf 安裝 curl

```sh
x dnf install curl
```

設置 dnf 使用的代理

```sh
x dnf proxy use http://127.0.0.0:8888
```
## 介紹



dnf 模組的目標是增強用户在命令列中使用 dnf 的體驗，主要體現在以下幾個方面：


1. 交互式 UI:
    - 提供系統支持安裝軟件包的交互式列表，以幫助用户更便捷地搜索軟件包，減少輸入錯誤。
    - 對於選中的軟件包，用户可以選擇安裝、重新安裝或查看信息等操作。
2. 更換鏡像源: 使用 `dnf mirror` 命令可以快速更換適合的 dnf 鏡像源，簡化繁瑣的配置過程，從而提高軟件包的下載速度（目前僅支持 fedora 和 centos，未來將支持更多發行版）
3. 使用代理: 提供 proxy 命令，使用户更靈活地管理 dnf 的代理設置。
4. 對於需要 root 權限的命令，我們使用 sudo 模組進行了封裝，省略了 sudo 前綴，確保所有命令格式統一為 `x dnf {subcmd}`。當然，非 root 用户在執行這些命令時仍需提供 sudo 密碼。

## Usage

```sh
x dnf [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `dnf` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dnf fz](/mod/dnf/fz.md) | 使用 fzf 作為交互式 UI 來選擇需要安裝的應用 |
| [x dnf install](/mod/dnf/install.md) | 通過 dnf 安裝應用 |
| [x dnf mirror](/mod/dnf/mirror.md) | 設置 dnf 的鏡像源 |
| [x dnf proxy](/mod/dnf/proxy.md) | 顯示或更改 dnf 當前使用的代理 |
