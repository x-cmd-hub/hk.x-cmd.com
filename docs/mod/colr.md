---
url: /mod/colr.md
---
# x colr

顏色查找器，用於查找 ansi color 和相應的顏色編碼。（支持 256color 和 RGB ）

## Examples

列出 256 color 中所有顏色的編碼和對應的近似顏色

```sh
x colr
```

顯示 8-color 的顏色編碼表

```sh
x colr 8
```

查找與 green 近似的顏色

```sh
x colr ls green
```

顯示 red 的近似顏色

```sh
x colr --red
```

查找與 rgb(0,128,0) 近似的顏色

```sh
x colr 0,128,0
```

查找與 #008000 近似的顏色

```sh
x colr #008000
```

輸出彩虹牛， 最小 rgb 顏色為 100， 最大 rgb 顏色為 200， 色域間隔為50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x colr 8](/mod/colr/8.md) | 顯示 8-color 的顏色編碼表 |
| [x colr 256](/mod/colr/256.md) | 顯示 256-color 的顏色編碼表 |
| [x colr fz](/mod/colr/fz.md) | 列出 256 color 中所有顏色的編碼和對應的近似顏色 |
| [x colr ls](/mod/colr/ls.md) | 查找與指定 8color 或 256color 顏色相近的顏色 |
| [x colr rgb](/mod/colr/rgb.md) | 查找與指定 RGB 顏色相近的顏色 |
| [x colr rainbow](/mod/colr/rainbow.md) | 彩虹色顯示輸出內容 |
