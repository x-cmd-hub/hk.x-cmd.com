---
url: /mod/ascii.md
---
# x ascii

ascii 模組是為處理 ASCII 相關任務（如查詢 ASCII 碼錶、以 ASCII 藝術畫顯示字符、圖片和藝術煙花等）而設計的模組。

除了 table 子命令採用 shell/awk 實現外，其餘的命令都採用 pkg 或 npm 來按需下載運行，例如 cfont 和 map 採用託管在 npm 上的模組，並通過 deno 以最小權限方式按需下載運行。

## Examples

示例: 查看 ASCII 碼錶

```sh
x ascii table
```

示例: 查看小寫字母的 ASCII 碼

```sh
x ascii table lower
```

示例: 查看 Ctrl-A 的 ASCII 碼

```sh
x ascii table ^A
```

示例: 查看十六進制 0x41 對應的字符

```sh
x ascii table 0x41
```

示例: 將 'x-cmd' 轉為 ASCII 藝術字

```sh
x ascii cfont x-cmd
```

示例: 設置紅藍漸變色藝術字

```sh
x ascii cfont x-cmd -g red,blue
```

示例: 居中顯示並設置紅色背景

```sh
x ascii cfont x-cmd -a center -b red
```

示例: 顯示 ASCII 煙花動畫 demo 1

```sh
x ascii firework -d 1
```

示例: 繪製 1-10 的 ASCII 折線圖

```sh
seq 1 10 | x ascii graph
```

示例: 在終端顯示 ASCII 世界地圖

```sh
x ascii map
```

示例: 將圖片轉換為 ASCII 藝術畫

```sh
x ascii imagec photo.jpg
```

示例: 在終端渲染 Mermaid 圖表

```sh
x ascii mermaid
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ascii table](/mod/ascii/table.md) | 查詢 ASCII 碼列表 |
| [x ascii cfonts](/mod/ascii/cfonts.md) | 將字符串轉為 ASCII 藝術字 |
| [x ascii imagec](/mod/ascii/imagec.md) | 採用 ascii-image-converter 將圖片轉為 ASCII 藝術畫 |
| [x ascii map](/mod/ascii/map.md) | 查看世界地圖 |
| [x ascii graph](/mod/ascii/graph.md) | 繪製 ASCII 折線圖 |
| [x ascii mermaid](/mod/ascii/mermaid.md) | 在終端中渲染 Mermaid 圖表 |
| [x ascii firework](/mod/ascii/firework.md) | 下載並運行 firework-rs 來模擬 ASCII 藝術煙花（按 esc 退出程序） |
