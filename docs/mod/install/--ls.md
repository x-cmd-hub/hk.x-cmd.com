---
url: /mod/install/--ls.md
---
# x install --ls

列出 install 模組收錄的所有軟件

## Examples

列出所有支持的軟件（終端下啓用交互 UI）

```sh
x install --ls
```

以 TSV 格式輸出所有軟件索引

```sh
x install --ls --tsv
```

## Usage

```sh
x install --ls [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tsv` | 以 TSV 格式輸出完整的軟件索引 |
| `--csv` | 以 CSV 格式輸出完整的軟件索引 |
