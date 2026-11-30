---
url: /mod/fsiter/--ls.md
---
# x fsiter --ls

列出目錄內容（支持過濾選項，無子命令時默認使用）

## Usage

```sh
x fsiter --ls [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要列出的目錄路徑（默認為當前目錄） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--file` | 只顯示文件（排除目錄） |
| `--folder` | 只顯示目錄/文件夾 |
| `--hidden` | 在結果中包含隱藏文件（以點開頭的文件） |
| `--hidden-only` | 只顯示隱藏的文件和目錄 |
