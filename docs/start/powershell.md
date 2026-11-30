---
url: /start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## 概述

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) 是微軟開發的跨平台命令列界面和腳本語言環境。最初設計用於系統管理，現已擴展為通用工具，支持 Windows、macOS 和 Linux。本文介紹如何將 x-cmd 集成到 Windows 平台的 PowerShell 中。

## 安裝 x-cmd

目前，在 `PowerShell` 中使用 x-cmd 需要通過 `Git-Bash` 調用。請確保系統已安裝 Git Bash，且 x-cmd 已在 Git Bash 環境中正確安裝。

::::ol
:::li 方式一：一鍵安裝（推薦）
執行以下 PowerShell 命令，x-cmd 將自動下載、安裝並配置：

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

這段命令會自動按需下載 Git Bash 和 x-cmd，並執行 `x pwsh --setup` 完成配置。
:::

:::li 方式二：使用 Git Bash 手動配置
在 Git Bash 中執行：

```bash
x pwsh --setup
```
:::
::::

:::info 重要提示：PowerShell 的執行策略
PowerShell 默認的執行策略可能為 Restricted，不允許運行任何腳本（包括配置文件），這會阻止 x-cmd 正常工作。

使用 `Get-ExecutionPolicy -List` 查看當前執行策略。推薦使用 `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` 設置執行策略，允許運行來自可信來源的腳本。

更多信息請參考 [PowerShell 執行策略](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) 和 [Set-ExecutionPolicy 文檔](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4)。
:::

## 主題定製

雖然 [x-cmd theme](/mod/theme.md) 只支持 POSIX shell，但可通過 [Oh My Posh](https://ohmyposh.dev/) 和 [starship](https://starship.rs) 讓 PowerShell 擁有驚豔的視覺效果：

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd 的 [ohmyposh](/mod/ohmyposh.md) 和 [starship](/mod/starship.md) 模組提供主題預覽和統一控制命令。安裝激活後，PowerShell 啓動時會自動加載主題，無需額外配置。

## `x pwsh --setup` 原理

`x pwsh --setup` 在 PowerShell 配置文件中添加：

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # boot up x-cmd.
```

這段代碼在 PowerShell 啓動時自動加載 `_index.ps1` 文件。可查看 [`x pwsh setup` 代碼](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) 和 [x-cmd 源碼](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1) 瞭解更多細節。

:::info
`Set-ExecutionPolicy Bypass -Scope Process` 用於設置當前進程權限級別為 `Bypass`，確保腳本順利執行。
:::

## FAQ

:::details 配置建議 {open}
如果使用 x-cmd 安裝了其他工具（如 fzf, asdf），需要按照這些工具的要求在配置文件中進行額外配置，建議在 x-cmd 的啓動代碼**之後**添加自定義配置代碼。
:::

:::details @命令的使用 {open}
由於 PowerShell 中 `@` 符號的特殊含義，x-cmd 的一些命令（如 `@gpt`, `@gemini`）在 PowerShell 環境已更改為 `a:gpt`, `a:gemini`。
:::

如有問題，歡迎到 [x-cmd 源碼倉庫](https://github.com/x-cmd/x-cmd) [反饋](/start/community.md)。
