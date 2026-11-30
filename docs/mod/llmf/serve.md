---
url: /mod/llmf/serve.md
---
# x llmf serve

啓動 API 服務器模式，提供 OpenAI 兼容的 HTTP 接口

## Examples

示例: 啓動 API 服務

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## Usage

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | 指定模型文件路徑（GGUF 格式） |
| `--mmproj` &lt;FPATH&gt; |  | 指定多模態投影模型路徑（LLaVA 視覺模型，GGUF 格式） |
| `-p`, `--port` &lt;PORT&gt; |  | 設置服務監聽端口 |
| `--host` &lt;IPADDR&gt; |  | 設置服務監聽地址 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--nobrowser` | 啓動時不自動打開瀏覽器 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | 傳遞原生 llamafile 服務器參數 |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | 生成文本的向量表示（Embedding），需使用 bge 系列模型 |


### x llmf serve --

傳遞原生 llamafile 服務器參數


- **Usage**:

```sh
x llmf serve -- <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | llamafile --server 的額外參數 |


### x llmf serve getembedding

生成文本的向量表示（Embedding），需使用 bge 系列模型


- **Usage**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要生成向量的文本字符串 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | 從文件讀取文本內容 |
