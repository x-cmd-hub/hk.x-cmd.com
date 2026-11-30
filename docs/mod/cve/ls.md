---
url: /mod/cve/ls.md
---
# x cve ls

流式輸出所有已緩存的 CVE 行。TTY 自動進入 fzf；管道輸出 TSV；若今年/去年文件超過 1 小時則自動刷新。

## Examples

自動：stdout 是 TTY 時進入 fzf 選擇器，管道則輸出原始 TSV；若今年/去年文件超過 1 小時則自動刷新

```sh
x cve ls
```

強制輸出原始 TSV（適合管道至 awk/grep/fzf --filter）

```sh
x cve ls --tsv
```

以人類可讀塊流式輸出每條記錄

```sh
x cve ls --yml
```

以 JSON 流式輸出每條記錄（每行一條）

```sh
x cve ls --json
```

以 CSV 流式輸出每條記錄

```sh
x cve ls --csv
```

等寬對齊表格（含表頭）

```sh
x cve ls --table
```

強制進入 fzf 選擇器（帶 --yml 預覽面板）

```sh
x cve ls fz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | 交互式 fzf 選擇器（預覽面板 = x cve info --yml &lt;id&gt;） |


### x cve ls fz

交互式 fzf 選擇器（預覽面板 = x cve info --yml &lt;id&gt;）


- **Usage**:

```sh
x cve ls fz|--fz
```