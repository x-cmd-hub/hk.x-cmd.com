---
url: /mod/termux.md
---
# x termux

全面的 Termux Android 實用工具。功能包括：
- 包管理（pkg 包裝器）
- 系統屬性查看（getprop 包裝器）
- Termux:API 集成（短信、電池、音量等）
- PRoot 發行版管理（無需 root 運行 Linux 發行版）



注意：Termux:API 功能需要安裝 Termux:API 應用和 termux-api 包。


::: tip 快捷命令：
- m = x termux（默認別名）
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## Examples

x-cmd 在 termux 環境中默認配置 m 為 x termux 的縮寫, m 取自單詞 machine 的第一個字母

```sh
m
```

安裝 Ubuntu 發行版

```sh
x termux pd install ubuntu
```

在 Ubuntu 發行版中運行 bash

```sh
x termux prun ubuntu bash
```

讀取並列出短信內容

```sh
x termux sms ls
```

發送短信。

```sh
x termux sms send -n <telephone number> <content>
```

朗讀輸入的文本內容

```sh
x termux say <read content>
```

讓手機震動指定時長（單位毫秒，默認 200 毫秒

```sh
x termux vibrate <number>
```

x-cmd 在 termux 環境中默認配置 m 為 x termux 的縮寫, m 取自單詞 machine 的第一個字母

```sh
m
```

安裝 Ubuntu 發行版

```sh
x termux pd install ubuntu
```

在 Ubuntu 發行版中運行 bash

```sh
x termux prun ubuntu bash
```

讀取並列出短信內容

```sh
x termux sms ls
```

發送短信。

```sh
x termux sms send -n <telephone number> <content>
```

朗讀輸入的文本內容

```sh
x termux say <read content>
```

讓手機震動指定時長（單位毫秒，默認 200 毫秒

```sh
x termux vibrate <number>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux pkg](/mod/termux/pkg.md) | Termux pkg 命令的增強版 |
| [x termux info](/mod/termux/info.md) | 輸出 Termux 各項信息, 基於 termux-info 命令信息美化而成. |
| [x termux prop](/mod/termux/prop.md) | 輸出 Termux 詳細的的系統屬性信息(近千項), 基於 getprop 命令信息美化而成. |
| [x termux vibrate](/mod/termux/vibrate.md) | 讓手機震動指定時長（單位毫秒，默認 200 毫秒 |
| [x termux change-repo](/mod/termux/change-repo.md) | 更改 Termux 軟件源鏡像，以加快軟件包下載速度或解決連接問題。 |
| [x termux say](/mod/termux/say.md) | 調用系統語音引擎朗讀指定文本。 |
| [x termux battery](/mod/termux/battery.md) | 查看電池狀態 |
| [x termux sms](/mod/termux/sms.md) | 手機短信管理. |
| [x termux vol](/mod/termux/vol.md) | 獲取或設置 Android 設備的音量級別（如媒體音量、通話音量等）. |
| [x termux open](/mod/termux/open.md) | 打開文件或者網絡鏈接, 注意, 只有當前在 Termux App, 才能打開文件管理器或者瀏覽器並顯示相關資源. |
| [x termux browse](/mod/termux/browse.md) | 打開網絡鏈接, 注意, 只有當前位於 Termux App 時, 才能打開瀏覽器並跳轉到該網頁. |
| [x termux prepare](/mod/termux/prepare.md) | 安裝必要的包以更好地在 termux 中運行 x-cmd |
| [x termux proot](/mod/termux/proot.md) | 用户態模擬 chroot 環境，讓非 root 用户在 Termux 中運行 Linux 發行版或隔離的文件系統。 |
| [x termux proot-distro](/mod/termux/proot-distro.md) | 基於 proot 的發行版管理工具，支持一鍵安裝和啓動 Ubuntu、Debian 等 Linux 發行版。 |
| [x termux alpine](/mod/termux/alpine.md) | Alpine Linux 發行版, 'x termux pd run alpine' 的快捷方式 |
| [x termux archlinux](/mod/termux/archlinux.md) | Arch Linux 發行版, 'x termux pd run archlinux' 的快捷方式 |
| [x termux debian](/mod/termux/debian.md) | Debian Linux 發行版, 'x termux pd run Debian' 的快捷方式 |
| [x termux fedora](/mod/termux/fedora.md) | Fedora Linux 發行版, 'x termux pd run fedora' 的快捷方式 |
| [x termux ubuntu](/mod/termux/ubuntu.md) | Ubuntu Linux 發行版, 'x termux pd run ubuntu' 的快捷方式 |
| [x termux suse](/mod/termux/suse.md) | SUSE Linux 發行版, 'x termux pd run suse' 的快捷方式 |
| [x termux prun](/mod/termux/prun.md) | 在指定的發行版中運行命令，等同於 `x termux pd run` |
