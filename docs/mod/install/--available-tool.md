---
url: /mod/install/--available-tool.md
---
# x install --available-tool

查詢當前系統支持的包管理器

## Examples

列出所有支持的包管理器（含未安裝的）

```sh
x install --available-tool
```

僅列出已安裝的包管理器

```sh
x install --available-tool --installed
```

## Usage

```sh
x install --available-tool [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--installed` | 僅顯示已安裝的包管理器 |
| `--printname` | 僅打印工具名稱 |
| `--tsv` | 以 TSV 格式輸出 |
| `--csv` | 以 CSV 格式輸出 |
| `--app` | 使用交互式 app 查看 |
