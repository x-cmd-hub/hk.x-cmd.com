---
url: /start/windows.md
---

# 在 Windows 系統安裝和使用 x-cmd

🎯 本文檔介紹如何在 Windows 系統的 `WSL`、`Git-Bash`、`Cygwin`、`Mingw` 環境中安裝和使用 `x-cmd`。

## 安裝 x-cmd

:::::ol
::::li 方法一: 使用 shell 腳本安裝（適合命令列用户）
適用於 WSL, Git-Bash（Git-For-Windows）, Cygwin, MinGw 環境，安裝方式與 [Linux 上的安裝方式](/start/linux.md)相同：

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd` 可在 `WSL1` 運行，但 `WSL1` 開發已停滯, 且 PKG 體系未針對 `WSL1` 適配。推薦在 `WSL2` 上使用
- `x-cmd` 針對 `Git-Bash` 進行了性能優化，但由於其機制，與 `WSL2` 相比仍存在一定的性能差異
:::
::::

::::li 方法二: 使用 `x-cmd.bat` 腳本安裝（適合命令列新手）
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) 是專為 Windows 用户準備的批處理腳本，無需管理員權限：

1. [下載 `x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)
2. 雙擊運行，等待完成安裝。安裝完成後自動進入命令列界面
3. 首次安裝後，`x-cmd.bat` 可作為快捷啓動方式，建議放在桌面

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info 關於 Windows SmartScreen 的警告
- Windows SmartScreen 會攔截未知來源的內容，這是安全機制
- 從 x-cmd 官網（HTTPS）下載的 `x-cmd.bat` 代碼開源並託管於 [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- 我們正在尋求通過 Windows Screen 認證，目前需要手動允許繞過攔截
:::
::::

::::li 方法三: 使用 Powershell 腳本安裝（適合 Powershell 用户）
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

該腳本將自動下載 `x-cmd.bat`, 執行安裝並配置 `x pwsh --setup`。

:::warning 執行策略
- 為執行 PowerShell 腳本，可能需要調整執行策略：
- 查看當前策略: `Get-ExecutionPolicy -List`
- 修改策略以允許運行腳本: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- 參考：[PowerShell 執行策略](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4)、[Set-ExecutionPolicy 文檔](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## 常見的安裝問題

### 沒有安裝權限

如果是 Windows Powershell 用户，安裝過程中可能遇到 Git for Windows 安裝權限受限的問題：

1. 從 [gitbash 的發佈頁面](https://github.com/git-for-windows/git/releases/) 下載對應架構的安裝包（如 Git-${version}-64-bit.tar.bz2），解壓
2. 運行其中 `bin` 目錄下的 `bash.exe`
3. 在打開的終端中運行 `eval "$(curl https://get.x-cmd.com)"` 完成安裝

## 使用 x-cmd

### 在 Posix Shell (Bash, Zsh) 上

安裝成功後, 歡迎閲讀 [入門指南](/start/get-started.md) ~ 該指南將引導您快速掌握 x-cmd 的核心功能。

### 在 Non-Posix Shell (Fish, Elvish, Nushell, Xonsh) 上

安裝成功後，運行對應命令以在打開目標 Shell 時自動加載 x-cmd：

```bash
x fish --setup
```

該命令會在 Fish 的加載文件中添加一行加載 x-cmd 的代碼。

更多 Non-Posix Shell 文檔：
- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## Windows 包管理器增強

x-cmd 提供以下模組改善包管理器體驗：

::::ul
:::li [x scoop](/mod/scoop.md)
由 scoop 社區支持的開源工具管理器；提供軟件快速搜索功能以及代理/鏡像配置功能。
:::
:::li [x choco](/mod/choco.md)
老牌的 Windows 軟件工具管理器。
:::
:::li [x winget](/mod/winget.md)
微軟官方提供的軟件工具管理器；提供軟件快速搜索功能以及代理/鏡像配置功能。
:::
::::

## WSL2 使用體驗增強

### 在 WSL 環境中與 Windows 更好交互

- 如果識別到 WSL，桌面應用行為會使用 Windows GUI 應用: `x open <file|url>`, `x browse <file|url>` 會打開 Windows 的默認瀏覽器
- [pwsh模組](/mod/pwsh.md) 使用 PowerShell 來實現一些主機信息的獲取和管理

### wslx 和 wslr 命令

從 v0.5.10 開始, 提供 `wslx` 與 `wslr` 以及 [wsl 模組](/mod/wsl.md) 改善 wsl 的使用：

```bash
# 在 wsl 環境中運行 x ls
wslx ls

# 在 wsl 環境中運行 jq, wslr 會加載 wsl 默認用户空間下的 binpath
wslr jq
```

## FAQ

:::details [限制軟件安裝情況下安裝 x-cmd](#沒有安裝權限) {open}
如果用户環境在安裝 x-cmd 過程中遇到 git for windows 安裝被限制，請參考"沒有安裝權限"章節中的解決方案。
:::

:::details 為什麼 x-cmd 不支持 Busybox-For-Windows？ {open}
當前 x-cmd 並不能直接在 **Busybox-For-Windows** 運行：
- `busybox for windows` 缺乏對部分系統文件的模擬
- 兼容會導致過度複雜的內部設計，降低工程質量
- 考慮用户實際使用場景以及 WSL2 已逐漸普及，暫時不作此技術方向上的開發
:::

:::details x-cmd 在 Windows 上的優化努力 {open}
1. 儘管 Git-Bash 有性能問題, 但 x-cmd 在 theme 等模組上做了適配，保證用户體驗
2. WSL2 提供了近乎完美的 Linux 體驗，x-cmd 在上面的運作效率良好
3. 為 Windows 用户提供 [pwsh](/mod/pwsh.md)、[scoop](/mod/scoop.md)、[winget](/mod/winget.md)、[choco](/mod/choco.md) 等模組
:::
