---
url: /mod/gg.md
---
# x gg

使用 Google Gemini AI 進行網絡搜索。結合 Google 搜索和 AI 生成的答案。

支持多種輸出格式（Markdown、原始文本）、來源引用和模型選擇。

結果默認緩存 1 小時。


::: tip 輸出模式：
--md：Markdown 格式（TTY 默認）

--raw：無格式純文本

--source：包含來源 URL（默認併發模式）

--source-detail：包含來源及內容預覽

--source-raw：僅包含來源 URL

--no-source：不包含來源 URL



模型：gemini-2.5-pro、gemini-2.5-flash、gemini-2.0-flash

提供商：gemini（默認）、hub
:::


## Examples

示例：搜索 x-cmd 的介紹

```sh
x gg "What is x-cmd?"
```

示例：搜索 2024 年歐洲盃冠軍，不顯示來源鏈接

```sh
x gg --no-source "Who won the euro 2024?"
```

示例：獲取 Markdown 格式的量子計算解釋

```sh
x gg --md "Explain quantum computing"
```

示例：獲取無格式的原始文本輸出

```sh
x gg --raw "Current bitcoin price"
```

示例：搜索最新 AI 新聞並顯示來源鏈接

```sh
x gg --source "Latest AI news"
```

示例：搜索 Python 教程並顯示詳細來源內容

```sh
x gg --source-detail "Python tutorial"
```

示例：使用特定模型處理複雜問題

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

示例：使用 flash 模型獲取快速響應

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

示例：設置緩存時間為 5 分鐘

```sh
x gg --cache-time 5m "Weather today"
```

示例：對穩定內容設置緩存時間為 1 天

```sh
x gg --cache-time 1d "Historical facts"
```

示例：使用 hub 提供商進行企業搜索

```sh
x gg --provider hub "Enterprise search"
```

示例：通過管道將文本傳給 gg 進行解釋

```sh
echo "Explain this code" | x gg --md
```

## Usage

```sh
x gg <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 搜索問題或請求內容 |
