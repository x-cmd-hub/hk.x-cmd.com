---
url: /mod/install/--printcmd.md
---
# x install --printcmd

僅打印軟件的安裝命令（不執行）

## Examples

打印 bun 的所有安裝方法

```sh
x install --printcmd bun
```

以 JSON 格式打印 bun 的所有安裝方法

```sh
x install --printcmd --json bun
```

## Usage

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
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
