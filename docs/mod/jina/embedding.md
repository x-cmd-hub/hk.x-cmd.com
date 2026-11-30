---
url: /mod/jina/embedding.md
---
# x jina embedding

用向量來表示文本的含義

## Examples

生成 "how are you" 字符串的向量數據

```sh
x jina embed generate how are you
```

生成 license 文件的字符串的向量數據

```sh
x jina embed generate --file license
```

通過流式生成 "how are you" 字符串的向量數據

```sh
echo how are you | x jina embed generate -
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | 向量模型管理 |
| [x jina embedding generate](#x-jina-embedding-generate) | 生成向量數據 |


### x jina embedding model

向量模型管理


- **Examples**:

以交互的方式列出可用的向量模型

```sh
x jina embed model ls
```

設置向量模型為 jina-embeddings-v2-base-en

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | 列出可用的向量模型 |
| [x jina embedding model set](#x-jina-embedding-model-set) | 設置向量模型 |
| [x jina embedding model get](#x-jina-embedding-model-get) | 獲取當前使用的向量模型 |


### x jina embedding model ls

列出可用的向量模型


- **Usage**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

設置向量模型


- **Usage**:

```sh
x jina embedding|embed model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名字 |


### x jina embedding model get

獲取當前使用的向量模型


- **Usage**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

生成向量數據


- **Examples**:

生成 "how are you" 字符串的向量數據

```sh
x jina embed generate how are you
```

生成 license 文件的字符串的向量數據

```sh
x jina embed generate --file license
```

- **Usage**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-d`, `--data` |  | 生成向量數據的文本 |
| `-f`, `--file` |  | 將文件內容作為生成向量數據的文本 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 以 yml 格式輸出結果 |
