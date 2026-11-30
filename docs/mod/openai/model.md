---
url: /mod/openai/model.md
---
# x openai model

獲取模型的信息

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | 列出所有模型 |
| [x openai model ll](#x-openai-model-ll) | 獲取模型的信息 |
| [x openai model set](#x-openai-model-set) | 設置模型 |
| [x openai model get](#x-openai-model-get) | 獲取當前使用的模型 |


### x openai model ls

列出所有模型


- **Usage**:

```sh
x openai model ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 輸出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

獲取模型的信息


- **Usage**:

```sh
x openai model ll
```

### x openai model set

設置模型


- **Usage**:

```sh
x openai model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型 |


### x openai model get

獲取當前使用的模型


- **Usage**:

```sh
x openai model get
```