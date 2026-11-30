---
url: /mod/install/--printinfo.md
---
# x install --printinfo

打印軟件的詳細信息和所有安裝方法（不執行）

## Examples

打印 bun 的詳細信息和所有安裝方法

```sh
x install --printinfo bun
```

以 JSON 格式輸出 bun 的詳細信息和所有安裝方法

```sh
x install --printinfo --json bun
```

## Usage

```sh
x install --printinfo|--cat [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要查詢的軟件名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出（供 AI Agent 使用） |
| `--yml` | 以 YAML 格式輸出 |
