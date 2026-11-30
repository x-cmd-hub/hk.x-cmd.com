---
url: /mod/df/cookbook-1.md
---

# x df - 您的磁盤空間管理大師

在日常的 Linux 或 macOS 系統管理中，`df` (disk free) 命令是我們檢查文件系統磁盤空間使用情況的得力助手。然而，有時我們不僅想知道空間用了多少，還想了解這些分區的掛載屬性。`x df` 命令應運而生，它巧妙地結合了傳統 `df` 命令和 `mount` 命令的輸出，為你提供一個更全面、更易讀的磁盤信息視圖。

`x df` 不僅增強了信息展示，還支持多種輸出格式，包括交互式的 TUI 應用、CSV 和 TSV 格式，以及原始的 `df` 輸出。讓我們一起探索它的強大功能吧！

## 智能的默認體驗：`x df`

當你直接運行 `x df` 時，它會展現出它的"智能"一面：

:::: ul
::: li **輸出接到終端 (TTY)**
會啓動 TUI，便於瀏覽各分區：文件系統、類型、容量、用量、**掛載路徑 (Mounted_path)**、**掛載屬性 (Mounted_attr)** 等。
:::
::: li **輸出被重定向或接到管道**
默認以 TSV 輸出，適合腳本或後續文本處理。
:::
::::

```sh
x df
```

這個命令的核心優勢在於，它不僅僅是 `df` 的簡單封裝。它會額外執行 `mount` 命令，解析其輸出，並將每個分區的掛載選項（如 `rw`, `noatime`, `nodiratime` 等）清晰地附加到結果中，讓你對分區的特性一目瞭然。

![df.1_1](/image/mod/df.1_1.webp)

::: tip
**表頭説明:**
不同的操作系統上，`x df` 輸出的表頭會略有差異，以適應各自 `df` 命令的特性：

- **Linux / Windows：** `Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr`
- **macOS：** `Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr`
:::

## CSV 格式輸出：`x df --csv`

對於需要將磁盤信息導入電子表格（如 Excel, Google Sheets, LibreOffice Calc）或用作其他數據處理程序輸入的用户，CSV (Comma-Separated Values) 格式無疑是最佳選擇。

使用 `x df --csv` 命令，你可以輕鬆獲取逗號分隔的磁盤分區信息。每一行代表一個分區，字段間用逗號隔開，並且包含由 `mount` 命令提供的額外掛載屬性。

```sh
x df --csv
```

![df.1_2](/image/mod/df.1_2.webp)

這使得數據分析和報告製作變得異常簡單。

## TSV 格式輸出：`x df --tsv`

TSV (Tab-Separated Values) 格式是另一種流行的純文本數據交換格式，尤其在命令列工具和腳本中非常受歡迎，因為它通常能更好地處理包含逗號的字段值。

`x df --tsv` 命令會輸出以製表符分隔的磁盤信息。如前所述，這也是 `x df` 在非終端輸出時的默認格式。

```sh
x df --tsv
```

![df.1_3](/image/mod/df.1_3.webp)

這種格式非常適合用 `awk`, `cut`, `sort` 等標準 Unix 工具進行後續處理。

## 原始數據輸出：`x df --raw`

有時，你可能需要獲取系統 `df` 命令最原始的輸出，但又希望它能有一些基礎的整理，比如按文件系統名稱排序。`x df --raw` 選項就是為此設計的。

它會執行系統自帶的 `df` 命令（在 Linux 上通常是 `df -aTh`，在 macOS 上是 `df -aYkh`，除非使用了 `--numeric` 選項），然後對其輸出進行排序（表頭行除外）。

```sh
x df --raw
```

![df.1_4](/image/mod/df.1_4.webp)

這個選項為你提供了一個乾淨、排序過的基礎 `df` 輸出，方便你進行自定義的分析或只是快速查看原始數據。

---

`x df` 通過整合 `df` 和 `mount` 的信息，並提供靈活的輸出選項，極大地增強了我們查看和管理磁盤空間的能力。無論是交互式探索、腳本自動化處理，還是數據導入分析，`x df` 都能提供便捷高效的解決方案。不妨現在就試試看，體驗它帶來的便利吧！
