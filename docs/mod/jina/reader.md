---
url: /mod/jina/reader.md
---
# x jina reader

獲取網頁信息

## Examples

獲取 x-cmd 網站的內容，以 Markdown 格式返回

```sh
x jina reader https://x-cmd.com
```

獲取 x-cmd 網站的內容，以 HTML 格式返回

```sh
x jina reader --html https://x-cmd.com
```

獲取 x-cmd 網站的內容，不使用本地和服務器上的緩存

```sh
x jina reader --nocache https://x-cmd.com
```

## Usage

```sh
x jina reader|r [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 網址 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--html` | 以 html 格式輸出結果 |
| `--txt` | 以 txt 格式輸出結果 |
| `--md` | 以 markdown 格式輸出結果 |
| `--nocache` | 不使用本地和服務器上的緩存 |
| `--screenshot` | 獲取網頁截圖 |
| `--imagecaption` | 描述網站上的圖片內容 |
