---
url: /mod/moonshot/model.md
---
# x moonshot model

模型查看與管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | 列出所有模型 |
| [x moonshot model set](#x-moonshot-model-set) | 設置模型 |
| [x moonshot model get](#x-moonshot-model-get) | 獲取當前使用的模型 |


### x moonshot model ls

列出所有模型


- **Usage**:

```sh
x moonshot model ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 輸出格式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

設置模型


- **Usage**:

```sh
x moonshot model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

獲取當前使用的模型


- **Usage**:

```sh
x moonshot model get
```