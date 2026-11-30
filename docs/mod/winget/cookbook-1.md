---
url: /mod/winget/cookbook-1.md
---

# x winget - 高效的 Windows 軟件包管理器

## 介紹

`x winget` 模組為 Windows 操作系統的開發者和系統管理員提供了一種高效的軟件包管理解決方案。它可以在 WSL2 或 Git Bash 等終端中運行，無需打開 PowerShell，即可方便地使用 `winget` 命令列工具安裝、更新和卸載 Windows 程序。  `x winget`  簡化了 Windows 軟件包管理流程，提高了效率，讓您更專注於開發任務。

## 主要功能

`x winget` 提供了以下主要功能：

::::ul
:::li 無縫集成
在 WSL2 或 Git Bash 等終端直接使用 winget 命令，無需切換終端
:::

:::li winget 命令集成
直接調用 winget 命令，快速安裝、更新和卸載軟件
:::

:::li 鏡像源設置
針對中國大陸用户，內置了鏡像源設置功能，一鍵切換到國內鏡像源（例如 USTC），加速下載速度
:::

:::li 強大的自動補全
提供強大的命令和參數自動補全功能，提升用户體驗
:::

:::li 代理設置
支持設置代理服務器，方便在受限網絡環境下使用
:::

:::li 搜索功能
集成了 DuckDuckGo 搜索，方便查找軟件信息。 提供兩種搜索模式：
- `x winget : <關鍵詞>`: 在 learn.microsoft.com 和 github.com/microsoft/winget-pkgs 上搜索關鍵詞
- `x winget :: <關鍵詞>`: 使用 DuckDuckGo 和 AI 模組，對搜索結果進行總結和篩選
:::
::::

## 快速上手

### 安裝軟件

使用 `install` 或 `add` 命令安裝軟件：

```bash
x winget install 7zip
```

這將使用 `winget` 安裝 7-Zip。  您可以通過添加 `-i` 或 `--installed` 參數列出已安裝的軟件，`-a` 或 `--all` 參數列出所有可安裝的軟件。

### 管理鏡像源

使用 `mirror` 命令管理 `winget` 的鏡像源：

- 設置 USTC 鏡像源：

```bash
x winget mirror set ustc
```

- 列出所有可用鏡像源：

```bash
x winget mirror ls
```

- 顯示當前鏡像源：

```bash
x winget mirror current
```

- 取消設置的鏡像源：

```bash
x winget mirror unset ustc  # 取消 USTC 鏡像源
x winget mirror unset all   # 強制重置所有鏡像源
```

### 設置代理

使用 `proxy` 命令設置 `winget` 的代理：

- 設置代理：

```bash
x winget proxy use http://127.0.0.1:8080
```

- 設置臨時代理 (僅對當前 shell 有效):

```bash
x winget proxy try http://127.0.0.1:8080
```

### 列出已安裝軟件

使用 `ls` 或 `list` 命令列出已安裝的軟件：

```bash
x winget ls
x winget ls -i # 等同於 x winget ls --installed
```

使用 `la` 命令列出所有可安裝的軟件：

```bash
x winget la
```

### 使用 DuckDuckGo 搜索

使用 `:` 或 `::` 命令在 DuckDuckGo 上搜索相關信息：

- 簡單搜索：

```bash
x winget : 7zip
```

- AI 輔助搜索：

```bash
x winget :: "winget source"
```

### 執行原生 winget 命令

使用 `--`  執行原生 `winget` 命令：

```bash
x winget -- search notepad++
```

## 總結

`x winget`  模組提供了一個簡單易用且功能強大的界面，用於管理 Windows 軟件包。 通過其提供的功能，您可以更高效地管理您的 Windows 系統軟件。  更多信息，請訪問 [https://x-cmd.com](https://x-cmd.com)。
