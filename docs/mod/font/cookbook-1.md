---
url: /mod/font/cookbook-1.md
---

# `x font` -- 字體安裝與美化終端

我們經常在後台收到為何終端顯示亂碼、如何擁有諸如 Powerline 符號或各種編程圖標的疑問。如果你也有這個困擾，那麼，`x font` 模組就是為你而打造的。

`x font` 模組的本意是提供一種快速、便捷地安裝 [Nerd Fonts](https://www.nerdfonts.com/) 和 [Noto Fonts](https://fonts.google.com/noto) 的方案。這個模組主要解決以下幾個核心問題：

::::ul
:::li 自動化安裝
幫助用户根據所需場景，自動識別並使用 `brew`、`apt` 或直接下載方式全局安裝字體
:::

:::li 中國區優化
對於中國區用户，我們優選了安裝方式和下載源，以避免了可能的網絡問題，確保字體能夠順利下載和安裝
:::

:::li 美化終端
通過安裝包含大量圖標字形的 Nerd Fonts，讓你的終端、TUI 軟件（如 Neovim、tmux、lazygit 等）以及各種提示符（如 Oh My Posh, Starship）能夠正確顯示各種圖標和符號，告別"豆腐塊"和亂碼
:::
::::

## 告別亂碼，擁抱美觀終端

在現代的開發環境中，一個美觀且功能強大的終端是提升效率和心情的關鍵。許多流行的終端工具、插件和主題（例如 Oh My Posh、Starship、Neovim 插件、Powerline 等）都依賴於特定的字體來顯示各種圖標、符號和連字。如果你的終端字體沒有正確配置，你可能會看到：

::::ul
:::li 亂碼或"豆腐塊"
無法顯示特定字符，顯示為方框或問號
:::

:::li 圖標缺失
提示符或工具中的漂亮圖標無法顯示
:::

:::li 排版不佳
代碼連字（ligatures）無法生效，影響代碼閲讀體驗
:::
::::

`x font` 就是為了解決這些問題而生。

## 什麼是 Nerd Fonts？

![nerd-fonts](/image/mod/font.1_1.webp)

[Nerd Fonts](https://www.nerdfonts.com/) 是一個項目，它將流行的編程字體（如 Fira Code, JetBrains Mono, Hack, Cascadia Code 等）與大量的圖標字形（glyphs）合併在一起。這些圖標字形來源於多個流行的圖標庫，包括：

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Powerline Symbols**
- **Material Design Icons**
- ...以及更多！

通過安裝 Nerd Fonts，你的終端就能夠顯示這些豐富的圖標，讓你的命令列界面更加直觀和美觀。

## 什麼是 Noto Fonts？

[Noto Fonts](https://fonts.google.com/noto) 是 Google 開發的一系列字體，旨在支持世界上所有的語言，消除"豆腐塊"（即當字體不支持某個字符時出現的方框）。其中，**Noto Color Emoji** 字體對於在終端中正確顯示全綵 Emoji 表情符號至關重要，尤其是在處理包含中文、日文、韓文等字符的文本時。

## `x font` 命令詳解

`x font` 模組旨在簡化字體安裝過程，讓你無需關心底層是 `brew` 還是 `apt`，也無需手動下載和解壓。

### TLDR (快速上手)

啓用 `fzf` 交互式 TUI 選擇並下載字體

```sh
x font i
```

考慮到終端使用以及常用的 TUI 軟件美化所需的圖標和連字，我們推薦使用 **Fira Code Nerd Font**。

```sh
x font install nerd/FiraCode
# 或
x font nerd installl FiraCode
```

### 核心子命令

::::ul
:::li 安裝字體 (`install` / `i`)
這是 `x font` 最常用的命令，用於安裝指定的 Nerd Font。
```bash
x font install nerd/<font_name>
# 示例：
x font i nerd/FiraCode         # 安裝 Fira Code Nerd Font (推薦)
x font i nerd/CascadiaCode     # 安裝 CaskaydiaCove Nerd Font
x font i nerd/JetbrainsMono    # 安裝 JetBrains Mono Nerd Font
x font i nerd/CascadiaCode     # 安裝 Cascadia Code Nerd Font
```
`x font` 會自動檢測你的操作系統並調選下載源，安裝到對應系統的目錄，並使用 `fc-cache` 刷新字體目錄緩存
:::

:::li 列舉 Nerd Fonts (`nerd` ls`)
如果你不確定有哪些 Nerd Fonts / `nerd 可供安裝，可以使用此命令查看支持的列表。
```bash
x font nerd
## 或者
x font nerd ls
```
執行此命令會列出所有 Nerd Fonts，並啓用 `fzf` 交互式 TUI 預覽字體信息，選擇字體進行下載
:::

:::li 獲取幫助 (`-h` / `--help`)
忘記命令或想查看更多選項時，隨時可以使用幫助命令。
```bash
x font -h
```
:::
::::

::: warning
安裝字體到系統後，還需要應用字體到具體的終端和編輯器上。不同的編輯器有不同的配置方法
:::

## 注意

安裝字體到系統後，<u>還需要應用字體到具體的終端和編輯器上</u>，不同的編輯器有不同的配置方法， 我們將部分方法收錄， 請查看[下一章](/mod/font/cookbook-2.md).

## 常見問題與故障排除

::::ul
:::li 亂碼或"豆腐塊"
**原因：** 最常見的原因是終端模擬器沒有配置使用 Nerd Fonts，或者安裝的字體不是 Nerd Fonts 版本。
**解決方案：** 確保你已經通過 `x font` 安裝了 Nerd Fonts，並且按照上述步驟正確配置了你的終端模擬器，選擇了以 "Nerd Fonts" 結尾的字體名稱。
:::

:::li 圖標不顯示
**原因：** 同上，終端未配置使用 Nerd Fonts，或者你使用的工具（如 Oh My Posh）配置的圖標集與你安裝的 Nerd Fonts 不完全匹配。
**解決方案：** 確認終端字體配置正確。如果仍有問題，檢查你的工具配置，確保它使用的圖標集在你的 Nerd Fonts 中有包含。
:::

:::li 網絡問題導致下載失敗
**原因：** 儘管 `x font` 對中國區網絡進行了優化，但偶爾仍可能遇到網絡波動。
**解決方案：** 嘗試重新運行 `x font install` 命令。如果問題持續，可以檢查你的網絡連接，或者嘗試手動從 [Nerd Fonts 官網](https://www.nerdfonts.com/font-downloads)下載字體文件並安裝
:::
::::

## 推薦字體

::::ul
:::li Fira Code Nerd Font
**推薦理由：** 極佳的可讀性，美觀的連字（ligatures）特性（如 `->` 會顯示為箭頭），廣泛的社區支持和應用。它是許多開發者首選的編程字體。
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**推薦理由：** [Cascadia Code](https://github.com/microsoft/cascadia-code) 是微軟專為開發者設計的等寬編程字體，也是 Windows Terminal 的默認字體，具備優良的可讀性與美觀性。Caskaydia Cove 則是在此基礎上由 Nerd Fonts 項目進行重新打包，額外加入大量編程符號與圖標。
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**推薦理由：** 專為開發者設計，擁有獨特的字形和出色的可讀性，同樣支持連字，是另一個非常流行的選擇。
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**推薦理由：** 確保你的終端能夠正確顯示全綵的 Emoji 表情，避免出現黑白或缺失的 Emoji。
`x font nerd install Noto`
:::
::::

## 總結

`x font` 模組極大地簡化了 Nerd Fonts 和 Noto Fonts 的安裝過程，特別是為中國區用户解決了網絡下載的痛點。通過簡單的命令，你就可以為你的終端注入新的活力，告別亂碼和缺失的圖標，享受一個真正美觀、高效的開發環境。

從現在開始，讓你的終端也變得賞心悦目吧！
