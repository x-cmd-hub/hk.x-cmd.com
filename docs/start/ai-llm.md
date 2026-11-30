---
url: /start/ai-llm.md
---

# AI/LLM 方面的工作

x-cmd 致力於以至簡方式引入 AI/LLM 的能力，以提升用户的工作效率。


## 本地模型與各廠家模型相得益彰，各顯所長

1. 我們以一致的方式封裝了 各 LLM 服務 CLI，用户可無縫地採用 `@gpt` 、`@gpt4` 、`@gpt`、 `@gemini`、 `@o` (ollama) ，聯合當前 shell 環境（變量，文件），與 LLM 進行對話。
2. 我們認為，本地 LLM 可以保護好隱私，可與雲端 LLM 相得益彰；我們的解決方案是以本地 LLM 與 雲端 LLM 的無縫交互，各顯所長的方式來構建。
3. 在本地模型服務上，我們着重支持 [ollama](https://ollama.ai)；基於實際使用的經驗，我們對 `ls`（查看本地下載模型）, `la`( 查看可用模型列表), `run`，`pull` 作了增強；另外基於 ollama api，我們同樣作為封裝，在此之上實現了與 openai、gemini、mistral、moonshot 模組一致的接口。


這裏是關於 gemini, ollama, gpt-4o 交互完成任務的演示。

## AI 應用模組

我們着重提升 LLM 在 命令列使用上的體驗，協助用户在 LLM 加持下 更高效地完成任務:

1. [co 模組 -- copilot](https://x-cmd.com/mod/co): x-cmd 將對所有可以進行 LLM 增強的 傳統命令進行增強，我們將增加 prompt 以減少 LLM 幻覺，最終目標是可以使其 llama 3 8B 等同等模型下 可以在大部分場景下根據用户的自然語言正確生成命令。
2. 所有命令列的結果都可以 pipe 到實現 chat 接口的 LLM CLI -- @o ( [ollama](/mod/ollama.md) ), @gpt( [openai](/mod/openai.md), gpt3.5 ), @gpt4 ( [openai](/mod/openai.md) gpt4 ), @gemini( [gemini](/mod/gemini.md) ) -- 或根據用户提示生成文本，或啓動聊天，對結果進行探討。
3. x-cmd 會充分發揮 LLM 的能力，提供一些 諸如 翻譯( tran ), 寫作( [writer](/mod/writer.md) ) , 本地圖片轉文字( llava )， 本地音頻轉文字 ( [whisper](/mod/whisper.md) ) 等 LLM 應用模組。

開發中，敬請關注:

1. 每個領域都可以量體裁衣，得益於 x-cmd 的 shell 易於粘合和擴展的本質，我們將利用x-cmd 模組機制，用 LLM Agent 技術來擴展傳統命令的功能。
2. x-cmd 將利用其 500+ 的 開源 pkg，為 LLM 注入更多的行動力。


這裏是關於 co 和 tran 的嘗試


## 相關的 [AI/LLM 模組](/mod/llmf.md)

- API Client:
  - [openai](/mod/openai.md): OpenAI Webservice 客户端
  - [gemini](/mod/gemini.md): Gemini Webservice 客户端
  - [mistral](/mod/mistral.md): Mistral Webservice 客户端
  - [moonshot](/mod/moonshot.md): Moonshot Webservice 客户端
  - [jina](/mod/jina.md): Jina Webservice 客户端

- 本地模型及應用模組:
  - [ollama](/mod/ollama.md): Ollama CLI 增強（ ls, la, run, pull 交互增強 ） 以及 Webservice 客户端
  - [llmf](/mod/llmf.md): 該模組提供本地模型的管理，並提供了 llamacpp 系的 api webservice 客户端
  - llava
  - [whisper](/mod/whisper.md)：本地 AI 語音識別

- 應用:
  - tran: 適用多種格式和批處理環境下的翻譯模組 ( TODO )
  - txt: 通過命令列管理文本內容
  - md: 通過語法高亮顯示，更優雅地預覽 Markdown 文檔。 ( TODO )
  - chat: Chatgpt 的命令列工具
  - coco: coco 提供了代碼相關的操作; 我們的語言模組提供 `,` 和 `,,` 支持
  - co: copilot 的縮寫，生成用於可在本地執行的 shell 命令，儘量一行代碼

## 相關的[AI/LLM 包](/pkg/whispercpp.md)

- [how2](/pkg/how2.md): how2 是一個在 Unix shell 中找到執行某項任務的最簡單法的工具。
- [catai](/pkg/catai.md): CatAI 是一個基於 TypeScript 開發的命令列的軟件，它允許用户在計算機上通過聊天界面運行 GGUF（Generalized Galerkin Unstructured Finite element）模型。
- [whispercpp](/pkg/whispercpp.md): whisper.cpp 是一個用 C/C++ 編寫的輕量級智能語音識別庫，是基於 OpenAI 的 Whisper 模型的移植版本，旨在通過深度學習模型實現音頻轉文字功能。
- llamafile:

## TODO

當前出現的 AI 類軟件實在太多，我們很難全部集成到 pkg 上。這裏先將未集成的 AI 工具列出，用户也可以參考:

- [LocalAI](https://localai.io/basics/getting_started/)

