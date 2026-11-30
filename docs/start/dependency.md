---
url: /start/dependency.md
---

# 運行依賴

`x-cmd` 設計之初便秉持**最小化依賴**的理念，確保用户無需額外安裝繁雜的組件，即可在各類系統環境中順暢安裝運行。

## 核心依賴系統預裝工具

x-cmd 的運行依賴於系統自帶的基礎工具（如 ls、cat、mkdir、find、curl、awk）；而對於其他功能擴展性工具（如 `7za`、`yq`、`fzf`），x-cmd 會在首次使用時在當前環境尋找, 如果找不到, 將從 x-cmd 的 pkg 官方源 ( 少數採用 pixi 方案則從 conda 官方源下載 )，無需用户手動預裝。

::::ul
:::li `curl`/`wget`
x-cmd 的網絡請求功能主要依賴於 `curl`。如果環境中沒有 curl，x-cmd 會自動使用 `wget` 下載 curl。
:::
:::li `awk`
x-cmd 的文本處理功能大量依賴了 awk。
:::
::::

## 關於 AWK

在不同環境下的 `awk` 版本可能存在差異，如正則表達式、UTF-8 的支持、流式處理的緩存策略等，我們盡最大的努力優化了兼容性。如遇異常，歡迎提交 [issue](https://github.com/x-cmd/x-cmd/issues)。

:::tip 為了方便復原和定位問題，請在 issue 中提供**報錯日誌/截圖**、**系統環境**、**AWK 版本**等相關信息。
:::

### 常見 AWK 實現

| awk | 系統 | 版本 |
| --- | --- | --- |
| mawk | debian 系/ubuntu 系 | 1.3.3/1.3.4 |
| nawk | macos | macos 11 (Big Sur，2020年發佈) 及以後系統所預裝的 nawk 版本 |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora 等系統 | |

### MacOS 與 nawk

**x-cmd 內的 awk 庫以文件為單位組織**，而 MacOS 10 (Catalina) 所自帶的 awk 是一個版本較舊的 nawk，該版本不接受多個 `-f <awk-filepath>` 參數。在該環境下使用 x-cmd，會出現報錯：`/usr/bin/awk: too many -f options`。

:::warning 為什麼不對舊版 nawk 做兼容？
2022 年設計 awk 模組時，實驗過幾種替代方案（如運行時生成合並 awk 文件），但弊處明顯:
1. 運行時增加臨時文件，帶來額外的文件系統開銷和管理成本
2. 每次啓動需要檢測依賴文件是否更新，帶來啓動開銷
3. 同一用户下會有多個 x-cmd 版本，增加生成文件的管理成本

考慮到不支持該項特性的 awk 只會越來越少，因此決定放棄對該 nawk 版本的支持。
:::

**解決方案**：

::::ol
:::li 方案一：升級 AWK
用户可以採用 `x cosmo use awk` 命令獲取 cosmo 提供的 awk 二進制，當 x-cmd 在環境加載後，該 awk 也會優先使用；或者使用 Homebrew 安裝 GAWK（`brew install gawk`）。
:::
:::li 方案二：升級 MacOS 系統
強烈建議用户升級 macOS 版本; 一方面，直至 2024 年新版的 MacOS 仍支持 Intel 版本；另一方面，升級後能及時獲取安全更新。
:::
::::
