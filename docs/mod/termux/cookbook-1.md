---
url: /mod/termux/cookbook-1.md
---

# Termux 打造便攜式終端環境

Termux 是一個運行在 Android 系統上的終端應用，具備類 Linux 的環境支持。通過它，用户可以在移動設備上使用標準的 Shell、包管理器、編程語言（如 Python、Node.js）、版本控制工具（如 Git）以及遠程連接工具（如 SSH）等。

對於需要隨時處理任務的開發者，系統管理員、自動化腳本使用者而言，Termux 提供了一個輕量、靈活且不依賴 root 權限的移動平台。

---

## 使用 `x termux` 優化 Termux 體驗

`x termux` 是 [x-cmd](https://x-cmd.com) 專為 Termux 環境打造的增強指令集，致力於簡化操作流程，提升配置效率，為新手用户提供更友好、易上手的終端體驗。

::: tip
另外 x-cmd 在 Termux 環境中提供更簡潔的運行方式 m，m 被默認映射為 x termux。這個命令別名來源於"machine"一詞，意在強調你正在使用的是一台可編程、可遠程控制的終端機器
:::

---

## x termux 常用增強功能概覽

### 包管理增強：簡化安裝流程

Termux 自帶的 pkg 命令，可以快速幫用户查找並安裝軟件。x-cmd 再次基礎上提供了更高層次的封裝：

::::ul
:::li 自動安裝依賴
當你運行某個未安裝命令時，x-cmd 會自動調用 pkg install 進行安裝，無需手動查找包名
:::

:::li 環境隔離策略
在桌面系統中，工具會被安裝到用户目錄中，不污染系統環境
:::

:::li 交互式包選擇界面
使用 m pkg 命令，可以通過 fzf 實現包搜索與選擇，提高用户操作體驗
:::

:::li 跨平台行為一致
無論是 Android、Linux、macOS，x-cmd 均保持一致的調用邏輯，讓你在不同平台都能享受統一體驗
:::
::::

- 使用 x-cmd 運行語言環境
```bash
x python  # 自動安裝並運行 Python
x node
```

- fzf 可視化包管理：使用 m pkg 命令，你可以在終端中打開交互式界面，瀏覽、搜索、選擇、安裝 Termux 包，無需手動敲命令或記憶複雜包名。
```bash
m pkg
```
![pkg_image](/image/mod/termux_pkg_image.webp)

---

### 快速切換軟件源鏡像

由於網絡環境差異，Termux 官方軟件源在部分地區可能存在訪問緩慢的問題。此時可以使用 `termux-change-repo` 命令切換至 TUNA、USTC、阿里雲等國內鏡像。x-cmd 用户可直接通過 m cr 快速選擇並應用鏡像源。
```bash
m cr
```

::: tip
該命令提供交互界面進行鏡像選擇，並自動備份、更新並刷新源配置，無需手動編輯文件
:::

![cr](/image/mod/termux_cr.webp)

### 系統信息查看工具（基於 `getprop` 的封裝）

Android 系統下的 getprop 命令可用於查看系統信息。但是因為數據量過大，導致手機上數據信息展示不完整，不便於用户查看。

x-cmd 提供的 pp 命令對其進行了美化封裝，並結合 fzf 提供了 交互式篩選能力，方便開發者、終端用户、自動化腳本快速查詢關鍵系統屬性。

1. 使用 fzf 交互式查看系統屬性
```bash
m pp
```
![m_pp](/image/mod/termux_pp.webp)

2. 進階用法示例
- 正則篩選屬性（以 `sms` 開頭）
```bash
m pp ^sms
```
- JSON 格式輸出 + 正則過濾
```bash
m pp -j ^gsm
```
- 查詢指定屬性值（如 SIM 運營商）
```bash
m pp get gsm.sim.operator.alpha
```

## 總結：讓 Termux 更高效、更易用的工具補充

藉助 `x termux`，Termux 用户可以在原生功能基礎上獲得更友好、更高效的終端使用體驗。無論是簡化依賴安裝還是以交互方式查看系統信息，這些增強功能都旨在降低上手門檻，提升日常使用效率。

**適合人羣包括：**

- 需要快速配置開發/遠程環境的用户
- 在移動設備上執行日常腳本、連接服務器的運維人員
- 希望提升交互體驗、避免手動配置的新手用户

`x termux` 不改變 Termux 的底層結構，而是作為功能增強補充，適用於多數非 root 環境，幫助你更輕鬆地將 Android 設備作為便攜終端使用。

如需獲取更多用法與支持，歡迎訪問 [x-cmd.com](https://x-cmd.com)。
