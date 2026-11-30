---
url: /mod/stat/cookbook-1.md
---

# x stat - 增強型文件信息查看工具

`x stat` 命令是對標準 `stat` 命令的增強，它提供更豐富的功能，包括多種輸出格式 (JSON, CSV, TSV) 和交互式用户界面 (TUI)。  它可以幫助你更方便快捷地查看文件信息。


## 快速上手

### 查看當前目錄下所有文件信息

使用 `x stat` 命令即可查看當前目錄下所有文件的詳細信息，默認以 TUI (文本用户界面) 的方式展示：

```bash
x stat
```

**demo**

### 查看指定文件信息

要查看特定文件的信息，只需將文件名作為參數傳入：

```bash
x stat testfile.txt
```

這將顯示 `testfile.txt` 文件的詳細信息。

### 不同的輸出格式

`x stat` 支持多種輸出格式，方便你將數據導入到其他工具或程序中：

::::ul
:::li JSON 格式
使用 `-j` 或 `--json` 選項輸出 JSON 格式的數據
```bash
x stat -j
```
:::

:::li CSV 格式
使用 `-c` 或 `--csv` 選項輸出 CSV 格式的數據
```bash
x stat -c
```
:::

:::li TSV 格式
使用 `-t` 或 `--tsv` 選項輸出 TSV 格式的數據
```bash
x stat -t
```
:::
::::

### 交互式用户界面 (TUI)

`x stat` 默認使用 TUI 顯示文件信息，提供更直觀的查看體驗。  你可以使用方向鍵和空格鍵來瀏覽文件信息。  如果你想強制使用 TUI，可以使用 `--app` 選項：

```bash
x stat --app
```

::: tip
x stat 支持多種輸出格式，滿足不同場景需求
:::

## 更多信息

請訪問我們的主頁瞭解更多信息：[https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
