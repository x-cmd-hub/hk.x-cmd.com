---
url: /mod/jina.md
---
# x jina

為 jina.ai 打造的命令列工具，提供獲取網頁內容、生成向量數據等等


::: tip
- Jina 私人令牌獲取: https://jina.ai/embeddings/#apiform
- 交互環境中可使用 `x jina init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x jina --cfg apikey=<apikey>` 添加私人令牌
:::


## Examples

獲取 x-cmd 網站的內容，以 Markdown 格式返回; 這是 'x jina reader https://x-cmd.com' 的簡寫形式

```sh
x jina https://x-cmd.com
```

獲取 x-cmd 網站的內容，以 HTML 格式返回

```sh
x jina reader --html https://x-cmd.com
```

列出所有的向量模型

```sh
x jina embed model ls
```

生成 "how are you" 字符串的向量數據

```sh
x jina embed generate how are you
```

生成 license 文件的字符串的向量數據

```sh
x jina embed generate --file ./license
```

通過流式生成 "how are you" 字符串的向量數據

```sh
echo how are you | x jina embed generate -
```

使用 "\n" 分隔符切割 LICENSE 文件中並查找 how are you 向量相似度最高的前三條句子

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

在文件 a 和文件 b 中查找哪個文件的內容與 how are you 的相似度最高

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

列出所有的信息檢索模型

```sh
x jina reranker model ls
```
## 介紹



Jina.ai 是一家專注於大型語言模型和媒體處理公司。基於 jina.ai 公司的接口，jina 模組主要提供了以下功能：


- 網頁內容獲取
- 生成文本向量
- 相關信息檢索排序檢索





## 主要特點
- 通過 jina模組的 Reader 功能，我們賦予了 AI 大模型便捷和實時獲取網站內容的能力。 無論是本地的 llmf， ollama 亦或是 Chatgpt ,Kimi 和 Gemini 都可以實時獲取網站內容並處理。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina init](/mod/jina/init.md) | 使用交互模式初始化配置 |
| [x jina --cfg](/mod/jina/--cfg.md) | 配置管理，可管理 apikey、請求默認代理等配置 |
| [x jina embedding](/mod/jina/embedding.md) | 用向量來表示文本的含義 |
| [x jina reranker](/mod/jina/reranker.md) | 信息檢索 |
| [x jina reader](/mod/jina/reader.md) | 獲取網頁信息 |
| [x jina search](/mod/jina/search.md) | 從網絡中搜索查詢，並返回前五條數據 |
