---
url: /mod/llmf/model.md
---
# x llmf model

本地模型管理，支持下載、導入、導出、查詢

## Examples

示例: 列出本地已下載模型

```sh
x llmf model ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | 管理默認模型設置 |
| [x llmf model ls](#x-llmf-model-ls) | 列出本地已下載的模型 |
| [x llmf model la](#x-llmf-model-la) | 交互式瀏覽所有可下載模型（TUI 界面） |
| [x llmf model info](#x-llmf-model-info) | 查看模型詳細信息 |
| [x llmf model which](#x-llmf-model-which) | 查詢模型的本地存儲路徑 |
| [x llmf model download](#x-llmf-model-download) | 從模型倉庫下載指定模型 |
| [x llmf model export](#x-llmf-model-export) | 導出本地模型到指定目錄 |
| [x llmf model import](#x-llmf-model-import) | 導入外部 GGUF 文件為本地模型 |
| [x llmf model remove](#x-llmf-model-remove) | 刪除本地已下載的模型 |


### x llmf model default

管理默認模型設置


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | 查看當前默認模型 |
| [x llmf model default set](#x-llmf-model-default-set) | 設置默認模型 |


### x llmf model default get

查看當前默認模型


- **Usage**:

```sh
x llmf model default get
```

### x llmf model default set

設置默認模型


- **Usage**:

```sh
x llmf model default set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |


### x llmf model ls

列出本地已下載的模型


- **Usage**:

```sh
x llmf model ls
```

### x llmf model la

交互式瀏覽所有可下載模型（TUI 界面）


- **Usage**:

```sh
x llmf model la
```

### x llmf model info

查看模型詳細信息


- **Usage**:

```sh
x llmf model info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |


### x llmf model which

查詢模型的本地存儲路徑


- **Usage**:

```sh
x llmf model which <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |


### x llmf model download

從模型倉庫下載指定模型


- **Usage**:

```sh
x llmf model download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |


### x llmf model export

導出本地模型到指定目錄


- **Examples**:

將本地 llava/llama-3-8b-v1_1/int4.gguf 模型導出到目標目錄裏面

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **Usage**:

```sh
x llmf model export <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |
| `#2` | 目標目錄路徑 |


### x llmf model import

導入外部 GGUF 文件為本地模型


- **Examples**:

將源文件導入為本地 llava/llama-3-8b-v1_1/int4.gguf 模型

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **Usage**:

```sh
x llmf model import <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 源文件路徑 |
| `#2` | 目標模型名稱 |


### x llmf model remove

刪除本地已下載的模型


- **Usage**:

```sh
x llmf model remove <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |
