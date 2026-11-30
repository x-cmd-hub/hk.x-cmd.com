---
url: /start/font.md
---

# 如何在不同平台上安裝字體

許多現代終端工具和界面美化方案依賴額外的字體包來正確顯示圖標、符號或裝飾性字符。常見場景包括：

- **增強文件列表顯示**：如 `lsd` 等工具，通過文件類型圖標提升可讀性
- **美化終端提示符**：如 [starship](/mod/starship.md)、[ohmyposh](/mod/ohmyposh.md)、[x theme](/mod/theme.md) 等，依賴字體顯示 Git 狀態、小圖標或其他裝飾信息

這些工具通常使用 [Nerd Fonts](https://www.nerdfonts.com/) 項目提供的補丁字體。Nerd Fonts 包含常見字體（如 FiraCode、Hack、JetBrains Mono 等）的補丁版本，集成了 Powerline 和數千個圖標。

::::ol
:::li 下載並安裝字體
使用 `x font` 模組查找並下載字體：

```bash
# 啓用 fzf 交互式 TUI 選擇並下載字體
x font i

# 直接下載指定字體
x font install nerd/FiraCode
```

> 關於 `x font` 模組的更多詳細內容，請參考相應的[專題文檔](/mod/font/cookbook-1.md)。
:::

:::li 設置終端字體
將字體安裝到系統後，還需要手動配置終端模擬器使用它。

**Windows Terminal**
1. 打開終端設置 --> 選擇"默認值" --> 點擊修改"外觀" --> 在字樣欄目選擇你想使用的字體 --> 點擊"保存"
   ![terminal_font.win](/image/start/terminal_font.win.1.webp)
2. 或者打開終端的 `settings.json`，將 `font.face` 設置為想使用的字體名稱：
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

設置完成後，重新啓動終端以確保字體生效。

**macOS Terminal**
1. 打開終端設置 --> 選擇"描述文件" --> 點擊"更改"字體 --> 在字樣欄目選擇你想使用的字體
   ![terminal_font.darwin](/image/start/terminal_font.darwin.1.webp)

設置完成後，重新啓動終端以確保字體生效。

如果圖標仍無法正常顯示，請確認終端中已正確設置字體名稱，或嘗試更換其他 Nerd Font 衍生版本。
:::
::::

## FAQ

:::details 其他終端模擬器和代碼編輯器如何配置字體？ {open}

更多終端模擬器和代碼編輯器的配置方法，請參考相應的[專題文檔](/mod/font/cookbook-2.md)。
:::
