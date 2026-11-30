---
url: /mod/font/cookbook-3.md
---

# 系統包管理器中的字體

有些時候, 可能不方便安裝 x-cmd, 但用户仍可以在目標主機採用包管理器安裝字體.

## brew -- 適用 macOS, Linux (通過 Linuxbrew)

brew 的字體包一般以 `font-` 開頭，並且通常位於 `homebrew/cask-fonts` 這個 Cask 倉庫中。

**搜索字體**

要搜索所有可用的字體包，可以使用：

```bash
brew search font-
```

或者，如果你知道字體名稱的一部分，例如 `fira-code`：

```bash
brew search font-fira-code
```

**安裝字體**

安裝 Fira Code Nerd Font：

```bash
brew install font-fira-code-nerd-font
```

安裝 Noto Sans CJK：

```bash
brew install font-noto-sans-cjk
```

安裝 Hack Nerd Font：

```bash
brew install font-hack-nerd-font
```

## apt -- 適用 Debian, Ubuntu, Kali 等系列發行版

`apt` 是 Debian 及其衍生發行版（如 Ubuntu, Kali Linux, Mint）的包管理器。字體包通常以 `fonts-` 開頭。

**更新包列表**

在搜索和安裝之前，建議先更新本地的包列表：

```bash
sudo apt update
```

**搜索字體**

要搜索字體，可以使用 `apt search` 命令。例如，搜索所有字體包：

```bash
apt search fonts-
```

搜索特定的字體，例如 `fira` 或 `noto`：

```bash
apt search fonts-fira
apt search fonts-noto
```

**安裝字體**

安裝 Fira Code 字體：

```bash
sudo apt install fonts-firacode
```

安裝 Noto CJK 字體（包含中日韓字符）：

```bash
sudo apt install fonts-noto-cjk
```

安裝 Powerline 字體（常用於終端美化）：

```bash
sudo apt install fonts-powerline
```

**Nerd Fonts 注意事項**

官方的 Debian/Ubuntu 倉庫中可能不直接提供所有最新的 Nerd Fonts。你可能需要：
1.  安裝 `fonts-hack-ttf` 或 `fonts-fira-code` 等基礎字體，然後手動下載 Nerd Font 補丁版本。
2.  添加第三方 PPA (Personal Package Archive)，例如 `ppa:rael-gc/ubuntu-fonts` (請自行驗證其安全性)。
3.  直接從 Nerd Fonts GitHub 倉庫下載並手動安裝（推薦方式，最靈活）。

## apk -- 適用 Alpine Linux

`apk` 是 Alpine Linux 的包管理器，以其輕量級和安全性著稱。

**更新包列表**

在搜索和安裝之前，建議先更新本地的包列表：

```bash
sudo apk update
```

**搜索字體**

要搜索字體，可以使用 `apk search` 命令。例如：

```bash
apk search font-
```

搜索特定的字體，例如 `noto`：

```bash
apk search font-noto
```

**安裝字體**

安裝 Noto 字體：

```bash
sudo apk add font-noto
```

安裝 Fira Code 字體（如果可用）：

```bash
sudo apk add font-fira-code
```

**Nerd Fonts 注意事項**

Alpine Linux 的官方倉庫中直接提供的 Nerd Fonts 較少。通常需要：
1.  手動下載 Nerd Fonts 並將其放置在 `/usr/share/fonts/TTF/` 或 `/usr/local/share/fonts/` 等目錄中。
2.  運行 `fc-cache -fv` 更新字體緩存。

## pacman -- 適用 Arch Linux, Manjaro, EndeavourOS 等系列發行版

`pacman` 是 Arch Linux 及其衍生發行版（如 Manjaro）的包管理器。

**更新包列表**

在搜索和安裝之前，建議先同步本地的包資料庫：

```bash
sudo pacman -Sy
```

**搜索字體**

要搜索字體，可以使用 `pacman -Ss` 命令。例如：

```bash
pacman -Ss font
```

搜索 Nerd Fonts：

```bash
pacman -Ss nerd-font
```

**安裝字體**

安裝 Fira Code 字體：

```bash
sudo pacman -S ttf-fira-code
```

安裝 Noto CJK 字體：

```bash
sudo pacman -S noto-fonts-cjk
```

安裝常用的 Nerd Fonts (例如 Hack Nerd Font)：

```bash
sudo pacman -S ttf-hack-nerd
```

安裝 Nerd Fonts 符號（如果需要單獨的符號字體）：

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**AUR (Arch User Repository) 注意事項**

許多最新的或不常用的 Nerd Fonts 可能在官方倉庫中找不到，但可以在 AUR 中找到。安裝 AUR 包通常需要一個 AUR 助手（如 `yay` 或 `paru`）。

例如，使用 `yay` 安裝 Fira Code Nerd Font：

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- 適用 Windows

`scoop` 是 Windows 上的一個命令列安裝器，類似於 macOS 上的 Homebrew。它通過 "buckets" 來組織軟件包。

**安裝 Scoop (如果尚未安裝)**

在 PowerShell 中運行：

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # 僅需運行一次
irm get.scoop.sh | iex
```

**添加字體 Bucket**

Scoop 的字體通常位於 `nerd-fonts` 或 `extras` 等 bucket 中。首先需要添加這些 bucket：

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**搜索字體**

要搜索字體，可以使用 `scoop search` 命令。例如：

```powershell
scoop search font
```

搜索 Nerd Fonts：

```powershell
scoop search nerd-font
```

**安裝字體**

安裝 Fira Code Nerd Font：

```powershell
scoop install fira-code-nerd-font
```

安裝 Hack Nerd Font：

```powershell
scoop install hack-nerd-font
```

安裝 Noto Fonts (可能在 `extras` bucket 中)：

```powershell
scoop install noto-fonts
```

**提示**

*   `scoop` 安裝的字體通常會自動註冊到 Windows 字體目錄中。
*   安裝後，你可能需要重啓終端或應用程序才能看到新安裝的字體。
*   `scoop` 提供了非常方便的方式來管理 Windows 上的字體，特別是 Nerd Fonts。


