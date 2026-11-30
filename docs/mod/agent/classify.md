---
url: /mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

使用 LLM 將內容自動分類到預定義的類別（--category 定義候選類別，參數 `-` 讀取 stdin）


::: info classify 使用 LLM 將內容自動分類到預定義的類別中。
通過 --category &lt;名稱&gt; &lt;描述&gt; 定義候選類別（可多次使用），

待分類內容可作為參數傳入；選項區域的 `-`（或 `--pipe`，須出現在內容參數之前）表示從管道/標準輸入讀取，

若同時提供了參數內容，stdin 會作為 &lt;STDIN&gt; 塊追加在後面。既沒有參數內容也沒有 `-` 時，報錯退出。

輸出兩個部分：第一行為類別名，空行後是多行 markdown 理由。

若沒有類別匹配，類別為 UNKNOWN，理由中按可能性順序列出候選類別。
:::


## Examples

示例: 分類用户反饋

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

示例: 用 `-` 從管道傳入內容

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## Usage

```sh
x agent classify [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-`, `--pipe` | 從管道/標準輸入讀取內容，作為 &lt;STDIN&gt; 塊追加到參數內容之後（須放在內容參數之前） |
| `--category` | 定義候選類別：--category &lt;名稱&gt; &lt;描述&gt;（可多次使用） |
