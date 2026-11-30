---
url: /mod/gtb.md
---
# x gtb

搜索和瀏覽 Project Gutenberg 中的書籍. 關於 Project Gutenberg，請訪問 https://www.gutenberg.org/

## Examples

示例: 列出所有可用的書籍

```sh
x gtb
```

示例: 搜索 Dumas 相關的書籍

```sh
x gtb search Dumas
```

示例: 使用交互式 UI 搜索 Shakespeare

```sh
x gtb search Shakespeare --app
```

示例: 使用交互方式瀏覽 ID 100 的書籍

```sh
x gtb show 100
```

示例: 獲取 ID 100 書籍的原文

```sh
x gtb txt 100
```

示例: 用瀏覽器打開 ID 100 的書籍

```sh
x gtb open 100
```

示例: 使用 DDGo 搜索 dumas 相關內容

```sh
x gtb : dumas
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gtb search](/mod/gtb/search.md) | 搜索符合條件的書籍 |
| [x gtb meta](/mod/gtb/meta.md) | 查看書籍數據的存儲位置和所有書籍 |
| [x gtb ddgo](/mod/gtb/ddgo.md) | 使用 DuckDuckGo 搜索相關信息 |
| [x gtb txt](/mod/gtb/txt.md) | 獲取書籍的原文本內容 |
| [x gtb show](/mod/gtb/show.md) | 使用交互方式的瀏覽書籍內容 |
| [x gtb open](/mod/gtb/open.md) | 使用默認瀏覽器查看電子書籍 |
