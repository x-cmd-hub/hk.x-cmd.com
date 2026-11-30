---
url: /start/alacritty.md
---

# Alacritty - 一款快速、跨平台的 OpenGL 終端模擬器

**Alacritty** 是一款專為性能而生的終端模擬器，以**極簡設計、極致速度**和**跨平台兼容性**為核心，廣受開發者歡迎。它由 Rust 語言開發，採用 OpenGL 進行 GPU 加速渲染，在文本輸出密集的場景中，依然能保持流暢滾動和響應。

相較於許多集成了標籤頁、遠程連接、多窗格等複雜功能的終端，Alacritty 選擇專注於**做一件事，並把它做到極致**：提供一個**快速、穩定、美觀的終端體驗**。如果你是命令列愛好者、系統管理員或程序員，並且希望擁有一個乾淨利落又極其高效的終端工具，Alacritty 是一個理想選擇。

![alacritty.bat](/image/start/alacritty.bat.webp)

## 安裝

Alacritty 在主流平台上均提供支持，用户可以選擇官方構建的安裝包，也可以根據需要從源碼自行構建。

::::ul
:::li Windows
提供兩種安裝方式：

- **[安裝版 (.msi)](https://github.com/alacritty/alacritty/releases)**：[Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — 點擊即可自動安裝，並在開始菜單中創建快捷方式
- **[便攜版 (.exe)](https://github.com/alacritty/alacritty/releases)**：[Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — 適合放入 U 盤或無需安裝的環境中運行
:::

:::li Linux
Alacritty 並未在所有發行版上提供預編譯包，但可以從源碼輕鬆構建：

1. 安裝依賴（以 Ubuntu 為例）：
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. 安裝 Rust 工具鏈：
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. 克隆源碼並編譯：
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

編譯生成的二進制文件位於 `target/release/alacritty`。

👉 查看完整安裝説明：[Linux 安裝指南](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
官方提供 `.dmg` 安裝包：[Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

下載後雙擊打開，將 **Alacritty** 拖入「應用程序」文件夾即可完成安裝。

或者通過 Homebrew 安裝：
```bash
brew install --cask alacritty
```
:::
::::

## 配置

Alacritty 採用 TOML 格式作為配置文件，具有清晰、易讀、易修改的特點。用户可以通過配置文件自由調整字體樣式、配色方案、鍵位綁定、光標樣式、窗口行為等各項細節。

::::ul
:::li 配置文件位置
- Linux/macOS：`~/.config/alacritty/alacritty.toml`
- Windows：`%APPDATA%\alacritty\alacritty.toml`

首次啓動後若未檢測到配置文件，Alacritty 會使用內置默認值。
:::

:::li 字體配置示例
設置 Alacritty 使用 `FiraCode Nerd Font` 字體，字號為 14：

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

更多詳盡的配置文檔請見：[官方配置手冊](https://alacritty.org/config-alacritty.html)
:::

:::li 搭配 X-CMD 使用
配置好字體後，使用 `x-cmd` 的 `theme` 模組一鍵切換主題風格：

```bash
x theme --app
```

![alacritty.theme.1](/image/start/alacritty.theme.1.webp)

也可以使用 `x-cmd` 集成的第三方美化工具，如 [Oh My Posh](/mod/ohmyposh.md) 和 [Starship](/mod/starship.md)：

![alacritty.theme.2](/image/start/alacritty.theme.2.webp)
:::
::::

## 項目資源

- GitHub 項目主頁：[github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- 配色方案資源庫：[alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
