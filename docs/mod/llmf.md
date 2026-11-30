---
url: /mod/llmf.md
---
# x llmf

基於 llamafile 運行本地大語言模型，無需依賴、無需配置。



主要功能：
- 啓動本地 API 服務器 (serve)，支持 OpenAI 兼容接口
- 命令列對話模式 (cli)，快速生成文本
- 交互式聊天 (chat)，支持多輪對話
- 模型管理 (model)，支持下載/導入/導出/查詢
- 文本分詞 (tokenize)，分析文本 token 數量



支持模型格式：GGUF、llamafile


::: tip 使用提示：
1. 首次使用運行 'x llmf init' 進行交互式配置
2. 使用 'x llmf serve --nobrowser' 啓動 API 服務
3. 在終端用 '@l' 快捷指令進行聊天
4. 模型存儲在 ~/.x-cmd/data/llmf/model/ 目錄
:::


## Examples

示例: 交互式初始化配置

```sh
x llmf init
```

示例: 啓動 API 服務

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

示例: 命令列快速生成文本

```sh
x llmf cli -p 'Write a Python function'
```

示例: 列出本地模型

```sh
x llmf model ls
```

示例: 下載指定模型

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# 介紹



llmf (LLM file) 是一個用來下載常用大語言模型的管理工具，目標是:


- 下載和管理大語言模型
- 採用 llamafile 運行 LLM（ llama.cpp 提供後台服務 以及 客户端兩種運行模式 ）
- 為其它的本地語言模型運行器提供模型，例如 [catai](/pkg/catai.md)



TODO:


- 根據用户本地的顯卡硬件情況，下載最佳的 llama.cpp 版本

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf serve](/mod/llmf/serve.md) | 啓動 API 服務器模式，提供 OpenAI 兼容的 HTTP 接口 |
| [x llmf cli](/mod/llmf/cli.md) | 命令列交互模式，快速執行單次文本生成任務 |
| [x llmf chat](/mod/llmf/chat.md) | 聊天模式，通過 OpenAI 兼容 API 進行多輪對話 |
| [x llmf model](/mod/llmf/model.md) | 本地模型管理，支持下載、導入、導出、查詢 |
| [x llmf tokenize](/mod/llmf/tokenize.md) | 文本分詞，分析文本轉換為 token 的數量和詳情 |
| [x llmf init](/mod/llmf/init.md) | 交互式初始化配置，引導設置默認模型和參數 |
| [x llmf --cfg](/mod/llmf/--cfg.md) | 配置管理，查看和修改持久化配置 |
| [x llmf --cur](/mod/llmf/--cur.md) | 當前會話默認值管理（臨時覆蓋，不持久化） |
