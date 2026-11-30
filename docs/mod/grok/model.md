---
url: /mod/grok/model.md
---
# x grok model

模型查看與管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x grok model ls](#x-grok-model-ls) | 列出所有模型 |
| [x grok model set](#x-grok-model-set) | 設置模型 |
| [x grok model get](#x-grok-model-get) | 獲取當前使用的模型 |


### x grok model ls

列出所有模型


- **Usage**:

```sh
x grok model ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 輸出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x grok model set

設置模型


- **Usage**:

```sh
x grok model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型 |


### x grok model get

獲取當前使用的模型


- **Usage**:

```sh
x grok model get
```