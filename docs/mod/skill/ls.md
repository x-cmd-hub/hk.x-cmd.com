---
url: /mod/skill/ls.md
---
# x skill ls

列出當前項目已激活的 skills


::: tip 不指定 --skill-dir 時，掃描所有 agent（claude、codex、gemini 及通用）
的項目目錄和全局目錄。使用 --agent 限定範圍。
:::


## Usage

```sh
x skill ls [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--agent` |  | 指定 AI Agent 類型 |
| `--skill-dir` |  | 指定 skills 存放目錄 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--id` | 僅輸出 skill ID 列表 |
| `--fzapp` | 使用 FZF 交互式瀏覽和管理 |
| `--preview` | 以人類可讀格式顯示 |
| `--tsv` | 以 TSV 格式輸出 |
| `--csv` | 以 CSV 格式輸出 |
