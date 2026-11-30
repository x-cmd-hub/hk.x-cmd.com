---
url: /mod/df.md
---
# x df

增強版 `df` 命令，結合 `df` 和 `mount` 輸出。

支持多種輸出格式：TUI 應用、CSV、TSV 和原始格式。



平台特定列：
- Linux/Windows: 文件系統、類型、大小、已用、可用、使用率、掛載路徑、掛載屬性
- macOS: 文件系統、類型、大小、已用、可用、容量、已用 inode、空閒 inode、inode 使用率、掛載路徑、掛載屬性


::: tip 默認行為（--auto）：
- TTY 環境：啓動交互式 TUI
- 管道輸出：TSV 格式
:::


## Examples

交互式查看磁盤使用（TTY）或 TSV 輸出（管道）

```sh
x df
```

以 TUI 應用方式查看磁盤空間

```sh
x df --app
```

CSV 格式輸出磁盤信息

```sh
x df --csv
```

TSV 格式輸出磁盤信息

```sh
x df --tsv
```

以純數字形式顯示磁盤大小（無單位轉換）

```sh
x df --numeric
```

## Usage

```sh
x df
```