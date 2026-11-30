---
url: /mod/rfc.md
---
# x rfc

RFC 文檔覆蓋了廣泛的互聯網協議、程序、過程和概念，是互聯網標準和實踐的主要文檔集。

## Examples

管道默認輸出 TSV,直接 grep/awk 處理

```sh
x rfc ls
```

輸出 CSV,適合 Excel/pandas 導入

```sh
x rfc ls --csv
```

終端下用交互式 UI 瀏覽 RFC 文檔

```sh
x rfc ls --app
```

查看 RFC 1003 文檔內容

```sh
x rfc txt 1003
```

在 RFC 網站搜索 csv 相關內容

```sh
x rfc : csv
```

使用 AI 搜索並總結 HTTP 協議

```sh
x rfc :: http protocol
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x rfc ls](/mod/rfc/ls.md) | 列出 RFC 所有的文檔 |
| [x rfc txt](/mod/rfc/txt.md) | 查閲 RFC 文檔 |
| [x rfc ddgo](/mod/rfc/ddgo.md) | 在 RFC 網站中搜索指定內容 |
| [x rfc ddgoai](/mod/rfc/ddgoai.md) | 在 RFC 網站中搜索指定內容並使用 AI 總結 |
