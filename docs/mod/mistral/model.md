---
url: /mod/mistral/model.md
---
# x mistral model

模型查看與管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mistral model ls](#x-mistral-model-ls) | 列出所有模型 |
| [x mistral model get](#x-mistral-model-get) | 獲取當前使用的模型 |
| [x mistral model set](#x-mistral-model-set) | 設置當前使用的模型 |


### x mistral model ls

列出所有模型


- **Usage**:

```sh
x mistral model ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 輸出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x mistral model get

獲取當前使用的模型


- **Usage**:

```sh
x mistral model get
```

### x mistral model set

設置當前使用的模型


- **Usage**:

```sh
x mistral model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |
