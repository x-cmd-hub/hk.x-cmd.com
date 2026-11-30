---
url: /mod/hn/cookbook-1.md
---

# x hn - 命令列 Hacker News 瀏覽器

`x hn` 模組提供了一個強大的命令列界面，用於瀏覽 Hacker News (HN) 網站上的新聞和信息。它允許你以交互式表格的方式查看 HN 的各種帖子，並提供便捷的鏈接打開和數據查看功能。

## 快速上手

默認情況下，`x hn` 顯示 HN 的熱門帖子 (top posts)：

```bash
x hn
```

你可以通過以下命令查看其他類型的帖子：

::::ul
:::li 最新帖子 (new posts)
`x hn new`
:::

:::li 最佳帖子 (best posts)
`x hn best`
:::

:::li 提問帖子 (ask posts)
`x hn ask`
:::

:::li 展示帖子 (show posts)
`x hn show`
:::

:::li 招聘帖子 (job posts)
`x hn job`
:::
::::

## 查看帖子詳情

使用 `item` 子命令查看指定帖子的內容：

```bash
x hn item <item_id>
```

`<item_id>` 為帖子的 ID 號。  你可以通過以下選項自定義輸出格式：

::::ul
:::li `--browse`
打開 HN 文章的評論頁面
:::

:::li `--link`
打開 HN 文章鏈接頁面 (如果存在)
:::

:::li `--reader`
使用 jina reader 獲取 HN 文章鏈接頁面的信息
:::

:::li `--preview`
使用預覽樣式顯示
:::

:::li `--csv`
使用 CSV 樣式顯示
:::

:::li `--json`
使用 JSON 樣式顯示
:::
::::

例如，查看 ID 為 12345 的帖子的評論頁面：

```bash
x hn item 12345 --browse
```

## 查看用户信息

使用 `user` 子命令查看 HN 用户的信息：

```bash
x hn user <user_id>
```

`<user_id>` 為用户的 ID 號。  同樣，你可以使用 `--app` (默認，人類可讀格式), `--csv`, `--json`  選項自定義輸出格式。

## 計算用户的 h-index

使用 `hi` 或 `hidx` 子命令計算用户的 h-index：

```bash
x hn hi <user_id>
```

`<user_id>` 為用户的 ID 號。

## 配置管理

`x hn` 提供了靈活的配置管理功能：

::::ul
:::li `init`
使用交互式模式初始化配置
:::

:::li `cfg`
管理配置項，例如數據存儲時間、數據位置和代理等信息。可以使用 `cfg set` 設置配置，`cfg cat` 查看當前配置。`cfg clear` 清除當前會話設置並恢復默認值
:::
::::

## 使用 DuckDuckGo 搜索

`x hn` 集成了 DuckDuckGo 搜索功能，方便你在 HN 網站上搜索信息：

::::ul
:::li `x hn : <關鍵詞>`
使用 DuckDuckGo 在 Hacker News 網站搜索相關信息
:::

:::li `x hn :: <關鍵詞>`
使用 DuckDuckGo 和 AI，在 Hacker News 中搜索相關的信息
:::
::::

## 其他功能

* **分頁顯示:**  `x hn` 支持分頁顯示大量帖子，方便瀏覽。
* **翻譯:**  結合其他工具，例如 `@zh` (簡體中文翻譯)，可以方便地翻譯 HN 帖子內容。
* **數據範圍:**  你可以指定查看帖子的範圍，例如 `x hn top 11,20` 查看 top 帖子中的第 11 到 20 條。

## 示例

::::ul
:::li 查看 HN 最佳帖子並使用預覽樣式顯示
`x hn best --preview`
:::

:::li 查看 HN top 帖子第 11 到 20 條，以 JSON 格式輸出
`x hn top --json 11,20`
:::

:::li 在 Hacker News 中搜索 "nodejs" 相關的信息
`x hn : nodejs`
:::

:::li 在 Hacker News 中搜索 "llama3" 相關的信息，並使用 AI 對結果進行輔助
`x hn :: llama3`
:::

:::li 翻譯 HN 最佳帖子的預覽樣式內容 (需要安裝相應的翻譯工具)
`x hn best --preview | @zh`
:::
::::

希望這份文檔能幫助你更好地使用 `x hn` 模組。  更多信息請訪問 [https://x-cmd.com](https://x-cmd.com)
