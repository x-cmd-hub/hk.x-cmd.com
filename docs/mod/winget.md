---
url: /mod/winget.md
---
# x winget

在 WSL2 或 Git Bash 終端中通過命令列調用 winget 安裝程序，實現 Windows 軟件包的快速安裝、更新和管理

## Examples

列出所有已安裝的軟件

```sh
x winget ls
```

使用 winget 安裝 7zip

```sh
x winget install 7zip
```

將鏡像源設置為中國國內鏡像源

```sh
x winget mirror set ustc
```

設置代理服務器的參數為 127.0.0.1:8080

```sh
x winget proxy use 127.0.0.1:8080
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x winget mirror](/mod/winget/mirror.md) | 管理 winget 的鏡像源 |
| [x winget install](/mod/winget/install.md) | 安裝指定的應用程序 |
| [x winget proxy](/mod/winget/proxy.md) | 顯示或更改 winget 當前使用的代理 |
| [x winget ls](/mod/winget/ls.md) | 列出已安裝軟件 |
| [x winget la](/mod/winget/la.md) | 列出可安裝的軟件 |
| [x winget ddgo](/mod/winget/ddgo.md) | 使用 DuckDuckGo 在 learn.microsoft.com 和 github.com/microsoft/winget-pkgs 搜索相關的信息 |
| [x winget ddgoai](/mod/winget/ddgoai.md) | 使用 DuckDuckGo 和 AI 模組在 learn.microsoft.com 和 github.com/microsoft/winget-pkgs 總結篩選相關的信息 |
| [x winget --](/mod/winget/--.md) | 執行 winget 原生命令 |
