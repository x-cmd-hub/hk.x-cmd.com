---
url: /mod/gm.md
---
# x gm

GraphicsMagick 是一個強大的圖像處理工具，類似於 ImageMagick。

本模組是為了幫助用户在沒有 graphicsmagick 的環境中，使用 pixi 快速安裝並使用 graphicsmagick。

關於 pixi，請訪問 https://prefix.dev/ 或者 'x pixi --help'。

## Examples

將 jpg 格式照片轉為 png 格式

```sh
x gm convert test.jpg test.png
```

調整圖片的大小

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

查看轉換圖片支持的格式

```sh
x gm convert -list formats
```

相當於 `gm -help` 命令

```sh
x gm -- -help
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gm --](/mod/gm/--.md) | 直接運行 gm 命令 |
