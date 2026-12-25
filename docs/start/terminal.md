---
url: /start/terminal.md
---

# 支持的 Terminal

x-cmd 是為跨平台命令列環境設計的工具，核心功能完全不依賴圖形化組件或特定終端特性。只要終端模擬器兼容 VT100 標準，您就可以在其中使用 x-cmd 的主要命令，無需額外配置。

::::ul
:::li 基礎功能無依賴
無論您使用的是 macOS 自帶的 Terminal.app、Linux 的 tty 或 Windows 的 PowerShell 窗口，x-cmd 都能在這些環境下運行其基礎命令。
:::

:::li 圖標與字符支持
某些模組或集成的第三方工具（如 `x theme`、`lsd`、`starship` 等）使用圖標提升用户體驗，依賴 [Nerd Fonts](/start/font.md) 等特殊字體。如果終端未正確配置，圖標可能顯示為亂碼或問號。

建議安裝並啓用包含圖標擴展的字體（[字體配置](/start/font.md)），這對以下工具尤為重要：
- **文件列表工具**：如 [lsd](/pkg/lsd.md)，使用圖標區分目錄、文件、符號鏈接
- **終端提示符主題**：如 [x theme](/mod/theme.md)、[starship](/mod/starship.md)、[ohmyposh](/mod/ohmyposh.md)
:::

:::li 圖像顯示支持
x-cmd 兼容可在終端內直接預覽圖片的工具（例如 [yazi](/pkg/yazi.md)），這類工具依賴終端支持 **Sixel 圖形協議** 或類似圖形擴展。

目前並非所有終端都支持 Sixel，建議使用支持圖像顯示的終端以啓用此類高級功能。
:::
::::

## 第三方終端

以下是我們測試過的一些流行的第三方終端模擬器：

| Terminal  | 平台                  | Sixel 圖像支持  | 備註説明                        |
|-----------|----------------------|----------------|--------------------------------|
| Alacritty | Linux, macOS, Windows| ❓ 未知         | 快速、輕量，但不支持圖像顯示        |
| Ghostty   | Linux, macOS, Windows| ❓ 未知         | 仍在開發中，現代化設計            |
| Tabby     | Linux, macOS, Windows| ✅ 支持         | 跨平台美觀，可啓用圖像預覽        |
| Terminus  | Linux, macOS, Windows| ❓ 未知         | Electron 構建，界面友好            |
| Kitty     | Linux, macOS         | ⚠ 非 Sixel，但支持圖像            | 採用自有圖像協議，不兼容 Sixel     |

系統自帶的終端（如 macOS 的 Terminal.app 或 Linux 發行版自帶的終端）通常優先考慮穩定性，可能在高級功能（如圖形顯示）方面有所欠缺。因此，許多用户選擇功能更豐富的第三方終端。

我們歡迎各種優秀的終端方案，無論是開源、商業還是閉源。如果您有好的推薦，歡迎在 [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224) 中分享。

## FAQ

:::details Windows 用户遇到顯示兼容性問題怎麼辦？ {open}

Windows Terminal 在某些特定場景下（例如在 `git-bash` 環境中使用 `tmux` 或 `fzf` 等工具時）可能存在顯示兼容性問題。如果遇到此類問題，可以考慮本頁推薦的支持 Windows 的第三方終端來避開該問題。
:::

在選擇終端時，建議結合功能需求與個人偏好進行權衡。x-cmd 致力於提供廣泛兼容性，並持續適配主流終端的發展趨勢。
