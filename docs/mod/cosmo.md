---
url: /mod/cosmo.md
---
# x cosmo

cosmo 系列的應用程序是指用 Cosmopolitan C Library 編譯的軟件工具。Cosmopolitan 是由 Justine Tunney 開發的開源項目，它旨在將 C/C++ 程序編譯成能在 Windows、Linux、macOS 等多個操作系統上運行的通用二進制文件（無需虛擬機或解釋器）。

關於 Cosmopolitan 項目的更多介紹，請訪問 https://justine.lol/cosmopolitan/


::: tip
`x cosmo <bin>` 默認使用 APE 加載程序（首次使用時自動下載）來執行 bin，相當於 `x cosmo --ape run <bin>`
:::


## Examples

交互式選擇要使用的程序

```sh
x cosmo
```

使用 cosmo 的 lua 二進制

```sh
x cosmo lua
```

將 lua 安裝到指定目錄

```sh
x cosmo -i lua <target directory>
```

以 TUI 方式在當前的 PATH 變量的目錄列表中選擇一個目錄，並將 `make` 安裝到該目錄下

```sh
x cosmo -i make
```
## 介紹



cosmo 模組皆在於幫助用户快速安裝並使用 [Cosmopolitan Libc](https://github.com/jart/cosmopolitan) 系列的二進制文件。



:::info

Cosmopolitan Libc 使 C 語言成為一種編譯一次，到處運行的語言，就像 Java 一樣，但它不需要解釋器或虛擬機。

相反，它重新配置了標準的 GCC 和 Clang，以輸出一個 POSIX 標準的多語言格式，可以在 Linux + Mac + Windows + FreeBSD + OpenBSD + NetBSD + BIOS 上以最佳性能和最佔用空間運行。

它是由傳奇程序員 [Justin Tunney](https://justine.lol/) 創建的。看她的作品，汝等大牛，亦將折服 !

:::



該模組默認使用 cosmo APE 加載程序來運行二進制文件:


- 避免了在 WINE 和 WSL 等環境中直接運行 cosmo 二進制所遇到的啓動問題
- 該方式的啓動所需時間更短



另外，模組還提供了:


- 交互式 UI: 輸入 `x cosmo`， 使用交互列表列出 cosmo 所有的二進制文件，以幫助用户更便捷地進行搜索，減少輸入錯誤。
- 全局安裝：用户可以使用 `x cosmo -i` 命令將二進制安裝到 `/usr/bin` 目錄，無需指定加載程序來執行。
- 模組集成: x-cmd 部分模組已經集成了 cosmo 的二進制，例如 make 和 qjs, 用户可直接 `x make` 和 `x qjs` 調用。

## Usage

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 應用程序名 |
| `#2` | 程序的參數 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cosmo use](/mod/cosmo/use.md) | 將工具安裝到當前用户的全局環境中 |
| [x cosmo unuse](/mod/cosmo/unuse.md) | 取消在全局環境中使用指定程序 |
| [x cosmo --install](/mod/cosmo/--install.md) | 將應用程序安裝到指定目錄 |
| [x cosmo --ape](/mod/cosmo/--ape.md) | 使用和註冊 APE 加載程序 |
| [x cosmo --run](/mod/cosmo/--run.md) | 運行 cosmo 系列的指定應用程序 |
| [x cosmo --add](/mod/cosmo/--add.md) | 安裝部署指定應用程序 |
| [x cosmo --ll](/mod/cosmo/--ll.md) | 列出所有可用的應用程序 |
| [x cosmo --ls](/mod/cosmo/--ls.md) | 以交互方式查看應用程序 |
| [x cosmo --which](/mod/cosmo/--which.md) | 獲取指定應用程序的安裝路徑 |
| [x cosmo --author](/mod/cosmo/--author.md) | 查看有關 Cosmopolitan 作者的更多信息 |
