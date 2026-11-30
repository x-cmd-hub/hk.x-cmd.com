---
url: /mod/gemini/model.md
---
# x gemini model

獲取模型的信息

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini model ls](#x-gemini-model-ls) | 列出所有模型 |
| [x gemini model ll](#x-gemini-model-ll) | 獲取模型的信息 |
| [x gemini model set](#x-gemini-model-set) | 設置模型 |
| [x gemini model get](#x-gemini-model-get) | 獲取當前使用的模型 |


### x gemini model ls

列出所有模型


- **Usage**:

```sh
x gemini model ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 輸出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x gemini model ll

獲取模型的信息


- **Usage**:

```sh
x gemini model ll
```

### x gemini model set

設置模型


- **Usage**:

```sh
x gemini model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型 |


### x gemini model get

獲取當前使用的模型


- **Usage**:

```sh
x gemini model get
```