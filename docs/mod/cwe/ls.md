---
url: /mod/cwe/ls.md
---
# x cwe ls

流式輸出所有已緩存的 CWE 行。TTY 自動進入 fzf；管道輸出 TSV；若緩存超過 30 天則自動刷新。

## Examples

自動：stdout 是 TTY 時進入 fzf 選擇器，管道則輸出原始 TSV；若緩存超過 30 天則自動刷新

```sh
x cwe ls
```

強制輸出原始 TSV（適合管道至 awk/grep/fzf --filter）

```sh
x cwe ls --tsv
```

以人類可讀塊流式輸出每條記錄

```sh
x cwe ls --yml
```

以 JSON 流式輸出每條記錄（每行一條）

```sh
x cwe ls --json
```

以 CSV 流式輸出每條記錄

```sh
x cwe ls --csv
```

等寬對齊表格（含表頭）

```sh
x cwe ls --table
```

強制進入 fzf 選擇器（帶 --yml 預覽面板）

```sh
x cwe ls fz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | 交互式 fzf 選擇器（預覽面板 = 完整記錄） |


### x cwe ls fz

交互式 fzf 選擇器（預覽面板 = 完整記錄）


- **Usage**:

```sh
x cwe ls fz|--fz
```