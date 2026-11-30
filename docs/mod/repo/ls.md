---
url: /mod/repo/ls.md
---
# x repo ls

列出所有已克隆的代碼倉庫

## Usage

```sh
x repo ls [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--raw` | 原始路徑輸出（provider/org/repo） |
| `--tsv` | TSV 表格格式輸出（provider, owner, name, filepath） |
| `--csv` | CSV 表格格式輸出 |
| `--app` | 交互式 csv app 瀏覽 |
| `--auto` | 自動模式（TTY→app, 管道→tsv） |
