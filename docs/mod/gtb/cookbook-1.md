---
url: /mod/gtb/cookbook-1.md
---

# x gtb - Project Gutenberg 電子書搜索與瀏覽

`x gtb` 模組提供了一個方便的命令列界面，用於搜索和瀏覽 Project Gutenberg 上的電子書。Project Gutenberg 是一個大型的數字圖書館，包含大量的公共領域書籍。

## 搜索書籍

你可以使用 `search` 或 `s` 命令來搜索符合特定條件的書籍。

```bash
x gtb search [關鍵詞]
```

例如，搜索包含 "Dumas" 的書籍：

```bash
x gtb search Dumas
```

你可以使用 `--csv` 參數以 CSV 格式輸出結果，或者使用 `--app` 參數以交互式 UI 查看結果：

```bash
x gtb search --csv Dumas  # CSV 格式輸出
x gtb search --app Dumas  # 交互式 UI 查看
```

## 查看書籍元數據

`meta` 命令可以查看書籍數據的存儲位置以及列出所有書籍：

```bash
x gtb meta
```

你可以使用 `which` 子命令查看書籍數據的存儲位置：

```bash
x gtb meta which
```

類似地，`ls` 子命令列出所有書籍，並支持 `--csv` 和 `--app` 參數：

```bash
x gtb meta ls  # 列出所有書籍
x gtb meta ls --csv # CSV 格式輸出
x gtb meta ls --app # 交互式 UI 查看
```

## 使用 DuckDuckGo 搜索

`x gtb : [關鍵詞]` 命令使用 DuckDuckGo 在 Project Gutenberg 網站上搜索相關信息：

```bash
x gtb : dumas  # 在 DuckDuckGo 上搜索 "dumas"
```

## 獲取書籍文本內容

`txt` 命令可以獲取指定書籍的原文本內容：

```bash
x gtb txt [書籍ID]
```

例如，獲取 ID 為 100 的書籍文本內容：

```bash
x gtb txt 100
```

## 交互式瀏覽書籍

`show` 命令允許你以交互方式瀏覽書籍內容：

```bash
x gtb show [書籍ID]
```

例如，交互式瀏覽 ID 為 100 的書籍：

```bash
x gtb show 100
```

## 使用瀏覽器打開書籍

`open` 命令使用默認瀏覽器打開書籍，支持 EPUB、文本和元數據三種格式：

```bash
x gtb open [書籍ID] [--pub|--txt|--meta]
```

例如，使用默認瀏覽器打開 ID 為 100 的書籍的 EPUB 版本：

```bash
x gtb open 100 --pub
```

## 快速上手

以下是一些常用的 `x gtb` 命令示例：

::::ul
:::li `x gtb`
列出所有書籍
:::

:::li `x gtb search Dumas`
搜索包含 "Dumas" 的書籍
:::

:::li `x gtb : dumas`
使用 DuckDuckGo 搜索 "dumas"
:::

:::li `x gtb show 100`
獲取 ID 為 100 的書籍的詳細信息
:::
::::

::: tip
更多命令用法請參考官方文檔
:::

更多信息，請訪問 [https://x-cmd.com](https://x-cmd.com)
