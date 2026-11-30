---
url: /mod/arp/cookbook-1.md
---

# x arp - 獲取 ARP 緩存表信息

`x arp` 模組用於顯示本地系統的 ARP 緩存表信息。它支持多種輸出格式，包括交互式 TUI 應用、CSV 和 TSV 格式，方便用户以不同方式查看和分析 ARP 表數據。

## 快速上手

最簡單的使用方法是直接運行 `x arp` 命令：

```bash
x arp
```

::: tip
此命令等同於 `x arp --auto`。系統會根據標準輸出是否連接到終端 (tty) 自動選擇輸出模式：連接到終端則啓動交互式 TUI 應用 (`--app`)；否則以 TSV 格式 (`--tsv`) 輸出。
:::

## 輸出格式選項

`x arp` 提供多種輸出格式選項，滿足不同需求：

:::: ul
::: li **`--app`（交互式 TUI）**
在終端下以 TUI 展示 ARP 表，便於瀏覽與篩選；stdout 接到終端時一般為默認行為。
:::
::: li **`--tsv` / `-t`**
TSV 輸出，便於導入表格或腳本處理。表頭：`ip, mac, if, suspicious, scope, type, vendor`。
:::
::: li **`--csv` / `-c`**
CSV 輸出，語義與 TSV 類似，僅分隔符不同。
:::
::: li **`--raw` / `-r`**
按原始格式輸出 ARP 數據。
:::
::::

## 高級選項

除了基本的輸出格式選項外，`x arp` 還提供一些高級選項：

:::: ul
::: li **`--all` / `-a`**
列出全部表項（含 MAC 為 `incomplete` 的項）；默認有時只顯示完整項。
:::
::: li **`--no-vendor` / `-n`**
不解析/展示廠商字段，輸出更短、更快。
:::
::::

## 示例

以下是一些 `x arp` 命令的示例：

:::: ul
::: li **以交互式 TUI 應用查看 ARP 表**

```bash
x arp --app
```
:::
::: li **以 TSV 格式輸出 ARP 表**

```bash
x arp --tsv
```
:::
::: li **以 CSV 格式輸出 ARP 表，並顯示所有條目**

```bash
x arp --csv --all
```
:::
::: li **以原始數據格式輸出 ARP 表，不顯示廠商信息**

```bash
x arp --raw --no-vendor
```
:::
::::

## 更多信息

歡迎訪問 [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp) 獲取更多信息。
