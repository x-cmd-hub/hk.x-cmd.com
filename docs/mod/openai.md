---
url: /mod/openai.md
---
# x openai

集成 OpenAI API，提供強大的 AI 能力，包括 ChatGPT 對話、文本生成、圖片創作、語音轉換等


::: tip
- 獲取 OpenAI 的私人令牌: https://platform.openai.com/api-keys
- 快速初始化配置：在交互環境中運行 `x openai init`，配置將本地保存
- 直接添加 API 密鑰：運行命令 `x openai --cfg apikey=<apikey>`
:::


## Examples

使用 OpenAI 生成 Git 提交信息

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

使用 OpenAI 把文件內容翻譯為中文

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

把文件內容翻譯為中文

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

生成一張狗的圖片

```sh
x openai image create --prompt "a dog"
```

將文本轉為語音

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## 介紹

OpenAI 模組是由 x-cmd 開發的命令列工具，用於與 OpenAI 的模型進行交互。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai init](/mod/openai/init.md) | 交互式初始化配置 |
| [x openai --cfg](/mod/openai/--cfg.md) | 配置管理，可管理 apikey、請求默認代理等配置 |
| [x openai --cur](/mod/openai/--cur.md) | 當前會話默認值管理 |
| [x openai chat](/mod/openai/chat.md) | 與 OpenAI 對話 |
| [x openai audio](/mod/openai/audio.md) | 語音和文字互相轉換 |
| [x openai image](/mod/openai/image.md) | 圖片生成 |
| [x openai finetuning](/mod/openai/finetuning.md) | 微調模型管理 |
| [x openai embedding](/mod/openai/embedding.md) | 文本向量計算 |
| [x openai model](/mod/openai/model.md) | 獲取模型的信息 |
