---
url: /mod/install/--env.md
---
# x install --env

打印當前系統環境信息

## Examples

打印當前系統環境（平台、架構、發行版等）

```sh
x install --env
```

以 JSON 格式輸出系統環境信息

```sh
x install --env --json
```

## Usage

```sh
x install --env [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出（供 AI Agent 使用） |
| `--tsv` | 以 TSV 格式輸出 |
| `--csv` | 以 CSV 格式輸出 |
