---
url: /mod/ask.md
---
# x ask

向 AI 發送請求並獲取回答。



特點：
- 過濾掉多餘解釋和思考過程，只輸出純淨結果
- 支持代碼生成、文本處理、問答等多種場景


::: tip 最佳實踐：
1. 描述儘量具體，AI 直接給出結果
2. 如需代碼，明確指定編程語言
3. 失敗時會返回非零退出碼，可配合腳本使用
:::


## Examples

示例: 向 AI 提問獲取解釋

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

示例: 生成 Python 代碼

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

示例: 生成 Conventional Commits 格式的提交信息

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

示例: 翻譯文本，只輸出譯文

```sh
x ask "Translate 'hello world' into French, output translation only"
```

示例: 總結長文本為要點

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## Usage

```sh
x ask
```