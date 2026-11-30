---
url: /mod/ascii/cookbook-1.md
---

# x ascii - ASCII 藝術與工具

`x ascii` 模組提供了一系列命令，用於處理 ASCII 相關的任務，包括查詢 ASCII 碼錶、生成 ASCII 藝術字、將圖片轉換為 ASCII 藝術畫、繪製 ASCII 折線圖、渲染 Mermaid 圖表以及模擬 ASCII 藝術煙花等。

## 查詢 ASCII 碼錶

使用 `table` 子命令可以查詢 ASCII 碼錶。該命令支持多種格式輸出，並可以根據需要篩選特定字符範圍的 ASCII 碼。

::::ul
::: li 以 CSV 格式輸出 ASCII 碼錶

```bash
# 以 CSV 格式輸出 ASCII 碼錶
x ascii table --csv
```

:::
::: li 列出所有小寫字母對應的 ASCII 碼

```bash
# 列出所有小寫字母對應的 ASCII 碼
x ascii table lower
```

:::
::: li 返回 Ctrl-A 對應的 ASCII 碼

```bash
# 返回 Ctrl-A 對應的 ASCII 碼
x ascii table ^A
```

:::
::: li 返回 0x11 對應的 ASCII 碼

```bash
# 返回 0x11 對應的 ASCII 碼
x ascii table 0x11
```

:::
::::

## 生成 ASCII 藝術字

`cfonts` (或 `cfont`) 子命令可以將文本轉換為 ASCII 藝術字。您可以自定義字體、顏色、背景色以及文本對齊方式等。

::::ul
::: li 將 `x-cmd` 轉為 ASCII 藝術字

```bash
# 將 "x-cmd" 字符串轉換為 ASCII 藝術字
x ascii cfont x-cmd
```

:::
::: li 漸變色 `red,blue`

```bash
# 將 "x-cmd" 字符串轉換為 ASCII 藝術字並設置漸變色為紅色和藍色
x ascii cfont x-cmd -g red,blue
```

:::
::: li 背景色與居中對齊

```bash
# 將 "x-cmd" 字符串轉換為 ASCII 藝術字，設置背景色為紅色，並居中顯示
x ascii cfont x-cmd -a center -b red
```

:::
::::

## 圖片轉 ASCII 藝術畫

`imagec` 子命令使用 `ascii-image-converter` 將圖片轉換為 ASCII 藝術畫。 你需要提供圖片文件路徑作為參數。

::::ul
::: li 圖片轉 ASCII 藝術畫

```bash
# 將圖片轉換為 ASCII 藝術畫 (將 <image_path> 替換為你的圖片路徑)
x ascii imagec <image_path>
```

:::
::::

::: tip
請將 `<image_path>` 替換為你的實際圖片文件路徑。支持常見圖片格式如 PNG、JPG、GIF 等。
:::

## 繪製 ASCII 折線圖

`graph` 子命令可以根據輸入的數據繪製 ASCII 折線圖。 輸入數據通常為一列數值，例如通過 `seq` 命令生成。

::::ul
::: li 繪製簡單 ASCII 折線圖

```bash
# 繪製一個簡單的 ASCII 折線圖
seq 1 10 | x ascii graph
```

:::
::::

## 渲染 Mermaid 圖表

`mermaid` 子命令允許在終端中渲染 Mermaid 圖表。 你需要提供 Mermaid 代碼作為輸入。

::: tip
Mermaid 代碼通常通過管道傳遞給命令，例如：
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## 模擬 ASCII 藝術煙花

`firework` 子命令下載並運行 `firework-rs` 來模擬 ASCII 藝術煙花。 你可以選擇不同的演示效果。

::::ul
::: li 使用 demo 1 顯示 ASCII 煙花

```bash
# 使用 demo 1 顯示 ASCII 藝術煙花
x ascii firework -d 1
```

:::
::::

::: warning
按 `esc` 鍵退出煙花程序
:::

## 總結

`x ascii` 模組提供了一套豐富的工具，可以幫助你輕鬆地創建和處理各種 ASCII 藝術作品。 從簡單的 ASCII 碼查詢到複雜的圖片轉換和煙花模擬，該模組都提供了便捷的命令列接口。

請訪問 [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii) 獲取更多信息。
