---
url: /mod/pandoc.md
---
# x pandoc

pandoc 是一個開源的文檔轉換工具，支持將多種文檔格式相互轉換，包括 Markdown、HTML、PDF 等。

本模組優先使用當前環境中的 pandoc 命令，若沒有，將幫助用户自動下載並使用 pandoc。

## Examples

將 Markdown 文件轉換為 HTML 文件

```sh
x pandoc -s input.md -o output.html
```

將網頁內容轉換為 Markdown 文件

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

列出所有支持的輸入格式

```sh
x pandoc --list-input-formats
```

相當於 `pandoc --help` 命令

```sh
x pandoc -- -help
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pandoc --](/mod/pandoc/--.md) | 直接運行 pandoc 命令 |
