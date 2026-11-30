---
url: /mod/worker/ls.md
---
# x worker ls

列出所有 Worker


::: tip 默認 TSV 輸出，各列含義為：name（Worker 名稱）、pid（進程 ID）、fingerprint（進程指紋）、stime（啓動時間戳）、state（ongoing 運行中 / done 已結束）。
需要結構化數據可用 --json 或 --yml。
:::


## Usage

```sh
x worker ls [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tsv` | 以 TSV 格式輸出 |
| `--json` | 以 JSON 格式輸出 |
| `--yml` | 以 YAML 格式輸出 |
