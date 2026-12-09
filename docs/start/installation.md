---
url: /start/installation.md
---

# 安裝指南

本指南概述如何在各種 Shell 環境和操作系統中安裝、更新和卸載 x-cmd。

x-cmd 是一個採用 Posix Shell 兼容語法開發的命令列庫/工具箱, 以靈活輕便為首要設計目標。為最大限度地減少對系統的影響，x-cmd 核心運行僅依賴系統預裝命令，並僅在用户目錄下活動，因此安裝和絕大部分使用場景並不需要 root 權限.

不同系統和 Shell 之間存在差異。感謝用户的反饋與支持, x-cmd 已針對這些差異提供相應的解決方案。

安裝成功後，歡迎閲讀 [入門指南](/start/get-started.md) ~ 該指南將引導您快速掌握 x-cmd 的核心功能，包括自動補全、主題定製、模組管理和包管理。

## 使用 Posix Shell 安裝腳本

最便捷的安裝方式是使用 x-cmd 官方提供的安裝腳本，託管在 [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html)。

該腳本採用 Posix Shell 兼容語法編寫, 用户可以採用 `curl` 或 `wget` 下載, 並直接在 **bash、zsh、dash、ash** 下運行。

::::ul
:::li 使用 `curl` 命令安裝
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li 使用 `wget` 命令安裝
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.cn.json,/start/install-cmd-wget.cn.json"
   btn="curl,wget"
   name="curl,wget"
   desc="curl 命令安裝,wget 命令安裝"
   size="large"
/>

## 在 Fish, Elvish, Nushell, xonsh, tcsh 下安裝

由於安裝腳本使用 POSIX shell 語法編寫，在非 POSIX shell 環境無法直接運行，請使用以下命令：

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

安裝後, 為了能在 Shell 啓動時自動加載 x-cmd, 使用 `x <shell-name> --setup` 命令配置：

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

專題文檔：
- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## 在 Windows 及 Powershell 上安裝

我們提供 [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) 批處理腳本下載, 雙擊即可觸發安裝。

同時, 也可以在 Powershell 下調用：

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- 詳細文檔：[windows 安裝](/start/windows.md)、[powershell 專題文檔](/start/powershell.md)

## 採用系統包管理安裝

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd 已正式進入 [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) —— 由 Homebrew 團隊為 macOS 和 Linux 維護並分發預編譯 bottle，無需本地編譯。

::::ol
:::li 運行命令進行安裝
```sh
brew install x-cmd
```
:::
:::li 安裝成功後，在當前用户環境下激活 <sup><Link href="/start/system-installation#%E5%BD%93%E5%89%8D%E6%94%AF%E6%8C%81%E7%9A%84%E7%B3%BB%E7%BB%9F%E5%8C%85%E7%AE%A1%E7%90%86%E5%99%A8"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd 已通過 [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644) 申請進入 Debian 官方倉庫。在此，特別感謝 [Benj. Mako Hill](https://mako.cc/)（Debian Developer）幫忙審閲並提供建議。

目前申請仍在推進中，當前進展如下：

1. 生成符合 Debian 政策的 `.deb` 包，並託管到評審者可訪問的位置。此步驟已完成，構建產物見 [GitHub Releases](https://github.com/x-cmd/x-cmd/releases)。

2. 搭建帶 GPG 簽名和 Release 元數據的官方 APT 源。倉庫骨架 [`x-cmd/deb`](https://github.com/x-cmd/deb) 已就緒，GPG 簽名正在補充中。

如果你熟悉 Debian 打包流程，歡迎在 ITP 上協助審核、測試，或推薦 Sponsor —— 在 [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644) 上回復即可，**感謝每一位幫 x-cmd 進入主流發行版的開發者**。

x-cmd deb 包使用以及打包過程詳見 [x-cmd.com/deb](https://x-cmd.com/deb/)。

#### 官方 APT 源（推薦）

::::ol
:::li 添加源
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li 更新源並安裝
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### 直接下載 .deb

不便添加源時，可從 GitHub Release 下載 `.deb`：

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

安裝成功後激活：

```sh
x-cmd
```

### RPM (Fedora)

x-cmd 已通過 [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) 申請進入 Fedora 官方倉庫。在此，特別感謝 Artur Frenszek-Iwicki（Fedora packager）幫忙審閲並提供建議。

目前申請仍在推進中，當前進展如下：

1. 完成符合 Fedora 政策的 `.rpm` 包，並經過多輪 review 迭代。最新提交的版本為 v0.10.10。

2. 在正式入倉前，已通過 Fedora 官方的 [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd) 提供當前可用版本，覆蓋 Fedora 44 / CentOS Stream 10 / Fedora rawhide。

如果你熟悉 Fedora 打包流程，歡迎在 Bugzilla 上協助 review，或推薦 Sponsor —— 在 [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) 上回復即可，**感謝每一位幫 x-cmd 進入主流發行版的開發者**。

x-cmd RPM 包使用以及打包過程詳見 [x-cmd.com/rpm](https://x-cmd.com/rpm/)。

#### 通過 COPR 安裝（推薦）

COPR 是 Fedora 官方的第三方構建分發服務，由 Fedora 基礎設施自動簽名，無需額外信任配置：

::::ol
:::li 啓用 COPR 源
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li 安裝 x-cmd
```sh
sudo dnf install x-cmd
```
:::
::::

安裝成功後激活：

```sh
x-cmd
```


### APK (Alpine)

x-cmd 已通過 [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) 申請進入 Alpine 官方倉庫。在此，特別感謝 [@qaqland](https://gitlab.alpinelinux.org/qaqland) 和 [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) 幫忙審閲並提供建議。

目前申請仍在推進中，當前進展如下：

1. 完成符合 Alpine 政策的 `APKBUILD`，並通過 CI 構建檢查。

2. 搭建帶 GPG 簽名的官方 apk 源。倉庫骨架 [`x-cmd/apk`](https://github.com/x-cmd/apk) 已就緒，簽名在補充中。

如果你熟悉 Alpine 打包流程，歡迎在 MR 上協助 review，或推薦 Sponsor —— 在 [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) 上回復即可，**感謝每一位幫 x-cmd 進入主流發行版的開發者**。

#### 官方 apk 源（推薦）

x-cmd 已建立官方 apk 源 [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk)，源內只有一個架構無關包：

::::ol
:::li 添加源
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li 更新源並安裝
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
源當前未啓用 GPG 簽名，因此安裝需加 `--allow-untrusted`；簽名上線後可去掉該選項。
:::

安裝成功後激活：

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd 當前發佈在 [AUR](https://aur.archlinux.org/packages/x-cmd)，由 x-cmd 團隊直接維護。長期目標是進入 Arch 官方倉庫（`pacman` 直接安裝），前提是找到一位 Trusted User 或 Developer 願意 sponsor。

目前進展如下：

1. AUR 包持續維護，跟隨 x-cmd 發佈同步更新。

2. Arch 社區判斷一個 AUR 包是否成熟到能晉升官方倉庫，看兩個信號：AUR 投票數（一般 10 票以上會開始吸引 TU/Dev 關注）和是否有 TU/Dev 願意 sponsor。

如果你裝過 x-cmd，歡迎在 [AUR 頁面](https://aur.archlinux.org/packages/x-cmd) 點個 Vote；如果你認識 Arch 的 TU 或 Developer，也歡迎推薦 x-cmd。**感謝每一位幫 x-cmd 進入主流發行版的開發者**。

::::ol
:::li 運行命令進行安裝
```sh
sudo yay -S x-cmd
# or
sudo paru -S x-cmd
```
:::
:::li 安裝成功後，在當前用户環境下激活 <sup><Link href="/start/system-installation#%E5%BD%93%E5%89%8D%E6%94%AF%E6%8C%81%E7%9A%84%E7%B3%BB%E7%BB%9F%E5%8C%85%E7%AE%A1%E7%90%86%E5%99%A8"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## 其它安裝方法

::::ul
:::li Docker 容器
在沒有預裝 `curl` 或 `wget` 的精簡 Linux 容器環境中，可以使用：

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- 參考：[Docker 模組文檔](/mod/docker.md)
:::

:::li SSH 遠程安裝
通過 scp 將 x-cmd 的 all-in-one 安裝包投送到遠程服務器的用户目錄中, 並觸發解壓和自動配置。

- 參考：[內網離線安裝](/start/airgap.md)
:::
::::

## 其它系統包管理器

| 包管理器 | 狀態 | 追蹤 |
|---------|------|------|
| apt | 審核中 | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | 審核中 | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | 審核中 | [Arch AUR 頁面](https://aur.archlinux.org/packages/x-cmd) |
| dnf | 審核中 | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## FAQ

### Q: 如何更新 x-cmd？

使用 `x upgrade` 命令：

```bash
x upgrade
```

或者再次運行安裝腳本：

```bash
eval "$(curl https://get.x-cmd.com)"
```

升級過程不會刪除舊版本的 x-cmd，也不會影響其他已打開的 shell 環境。詳見 [升級文檔](/start/upgrade.md)。


### Q: 如何卸載 x-cmd？
運行：

```bash
x uninstall self
```

這會刪除 `~/.x-cmd.root` 目錄並清除 shell 配置文件（如 `~/.bashrc`）中的 x-cmd 加載命令。

卸載前請確保沒有活躍的進程在調用 x-cmd。詳見 [卸載文檔](/start/uninstall.md)。

