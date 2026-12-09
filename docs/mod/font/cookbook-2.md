---
url: /mod/font/cookbook-2.md
---

# 字體安裝後的關鍵一步：配置終端模擬器和編輯器

**重要提示：** 僅僅將字體安裝到你的系統（例如通過 `x font install` 命令），並不意味着你的終端模擬器或代碼編輯器會自動使用它！你還需要手動配置這些應用程序，告訴它們使用你新安裝的字體，特別是 Nerd Font 這種包含特殊符號的字體。

以下是常見終端模擬器和代碼編輯器的配置方法示例：

## VS Code 集成終端

1.  在左下角進入 <ruby>設置<rt>Settings</rt></ruby>。
2.  在搜索框中輸入 `terminal.integrated.fontFamily`。
3.  將其值設置為你安裝的 Nerd Font 名稱，例如 `"FriaCode Nerd Font"`。
4.  接着搜索 `terminal.integrated.fontLigatures`，勾選此選項以啓用字體連字（如果字體支持）。

或者，添加一項 JSON 配置：

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  打開終端設置，快捷鍵 <kbd>ctrl</kbd> + <kbd>,</kbd>
2.  選擇“默認值” --> 點擊修改“外觀” --> 在字樣欄目選擇你想使用的字體 --> 點擊“保存”。
    ![terminal_font.win](/image/start/terminal_font.win.1.webp)
2.  在左側導航欄中，選擇你想要配置的 `Profile` (如 `PowerShell`, `CMD`, `WSL`)。
3.  或在左下角進入編輯 `settings.json` 文件（通過 `Settings` 界面左下角的 "Open JSON File" 按鈕）：
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
            "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  打開終端設置，快捷鍵 <kbd>⌘</kbd> + <kbd>,</kbd>
2.  導航到 `Profiles` -> `Text`
3.  在 `Font` 部分，搜索並選擇字體
4.  從列表中選擇你安裝的 Nerd Font，例如 `Fira Code Nerd Font`
5.  如果字體支持連字（如 Fira Code），勾選 `Use ligatures` 以啓用。

![iTerm2-SetupFont](/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  打開終端設置，快捷鍵 <kbd>⌘</kbd> + <kbd>,</kbd>
2.  選擇 “描述文件” --> 點擊 “更改...” 字體 --> 在字樣欄目選擇你想使用的字體。
    ![Terminal.app-SetupFont](/image/start/terminal_font.darwin.1.webp)

## Warp (跨平台)

1. 點擊右上角頭像 -> 選擇 “Settings”
2. 搜索配置 “font” -> 選擇對應字體

![Warp-SetupFont](/image/mod/font.2_2.webp)

## Alacritty (跨平台)

1.  編輯你的 `alacritty.yml` 配置文件（通常位於 `~/.config/alacritty/alacritty.yml`）。
2.  找到 `font` 部分，修改 `normal`、`bold`、`italic` 的 `family` 為你安裝的 Nerd Font 名稱。
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # 替換為你安裝的字體名稱
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # 字體大小，可根據需要調整
    ```

## Kitty (跨平台)

1.  編輯你的 `kitty.conf` 配置文件（通常位於 `~/.config/kitty/kitty.conf`）。
2.  添加或修改以下行：

    ```properties
    font_family         FriaCode Nerd Font # 替換為你安裝的字體名稱
    bold_font           auto
    italic_font         auto
    font_size           14.0 # 字體大小，可根據需要調整
    disable_ligatures   never # 啓用連字
    ```

## Ghostty (跨平台)

編輯你的 `config` 配置文件（通常位於 `~/.config/ghostty/config`）

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  打開 `GNOME Terminal` -> 右鍵或在導航中選擇 -> `Preferences` (或 `首選項`)。
2.  選擇你想要配置的 `Profile` (或 `配置文件`)。
3.  在 `Text` (或 `文本`) 選項卡下，勾選 `Custom font` (或 `自定義字體`)。
4.  點擊字體選擇按鈕，然後選擇你安裝的 Nerd Font。

## Konsole (Linux)

1. 在導航欄中選擇 "Settings"，進入設置
2. 在 `Profiles` 中點擊 "New" 或 "Edit" 目標配置的 `Profile`
3. 進入配置後選擇 "Appearance" -> 點擊 Font "Choose..."，然後選擇你安裝的 Nerd Font。

## Termux (Android)

1. 選擇目標字體文件重命名並移動到 `~/.termux/font.ttf`
2. 運行 `termux-reload-settings` 命令進行應用

:::tip
使用 `font` 模組下載字體資源後會檢測是否為 Termux 環境進入單選字體交互模式，在 <kbd>Enter</kbd> 完成選擇後將自動執行上述操作完成字體啓用

```sh
x font
```
:::

## 驗證字體是否生效

配置完成後，請務必**重啓**你的終端模擬器或代碼編輯器。然後，你可以嘗試以下方法來驗證字體是否正確顯示：

*   **顯示 Powerline/Oh My Posh/Starship 符號：** 如果你使用了這些工具，觀察你的提示符（prompt）是否顯示了正確的箭頭、分支、鎖等特殊符號。這是驗證 Nerd Font 圖標字符集是否生效的最直接方式。
*   **顯示文件類型圖標：** 使用 `x yazi` 或 `x eza -l --icons` 命令。如果你的文件管理器或主題（如 `lsd` 或 `eza` 配合 Nerd Font）支持，會顯示文件和文件夾的圖標。
*   **顯示 Emoji：** 嘗試在終端中輸入一些 Emoji 表情（例如 `😀🚀✨`），看它們是否能正常顯示彩色版本。
*   **代碼連字：** 如果你安裝了支持連字的字體（如 Fira Code），在終端或 VS Code 中輸入 `->`、`=>`、`!=`、`===` 等，看它們是否合併成一個更美觀的符號。

如果以上驗證步驟都成功，恭喜你，你的新字體已經成功在終端和編輯器中生效了！
