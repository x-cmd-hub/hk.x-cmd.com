---
url: /mod/jina/reranker.md
---
# x jina reranker

信息檢索

## Examples

列出所有的信息檢索模型

```sh
x jina reranker model ls
```

使用 "\n" 分隔符切割 LICENSE 文件中並查找 how are you 向量相似度最高的前三條句子

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

在文件 a 和文件 b 中查找哪個文件的內容與 how are you 的相似度最高

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | 信息檢索模型管理 |
| [x jina reranker generate](#x-jina-reranker-generate) | 信息檢索 |


### x jina reranker model

信息檢索模型管理


- **Examples**:

以交互的方式列出可用的向量模型

```sh
x jina reranker model ls
```

設置向量模型為 jina-reranker-v1-base-en

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | 列出可用的排序模型 |
| [x jina reranker model set](#x-jina-reranker-model-set) | 設置信息檢索模型 |
| [x jina reranker model get](#x-jina-reranker-model-get) | 獲取當前使用的信息檢索模型 |


### x jina reranker model ls

列出可用的排序模型


- **Usage**:

```sh
x jina reranker model ls
```

### x jina reranker model set

設置信息檢索模型


- **Usage**:

```sh
x jina reranker model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名字 |


### x jina reranker model get

獲取當前使用的信息檢索模型


- **Usage**:

```sh
x jina reranker model get
```

### x jina reranker generate

信息檢索


- **Examples**:

使用 "\n" 分隔符切割 LICENSE 文件中並查找 how are you 向量相似度最高的前三條句子

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

在文件 a 和文件 b 中查找哪個文件的內容與 how are you 的相似度最高

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **Usage**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-t`, `--top` | 展示條數 |
| `--yml` | 以 yml 格式輸出結果 |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | 需查詢信息 |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | 分隔符 |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | 需要檢索的文件 |


### x jina reranker generate -q

需查詢信息


- **Usage**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

分隔符


- **Usage**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

需要檢索的文件


- **Usage**:

```sh
x jina reranker generate -f|--file <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件路徑 |
