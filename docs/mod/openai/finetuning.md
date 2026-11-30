---
url: /mod/openai/finetuning.md
---
# x openai finetuning

微調模型管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai finetuning ls](#x-openai-finetuning-ls) | 列出組織微調作業 |
| [x openai finetuning create](#x-openai-finetuning-create) | 創建一個微調作業 |
| [x openai finetuning retrieve](#x-openai-finetuning-retrieve) | 獲取有關微調作業的信息 |
| [x openai finetuning cancel](#x-openai-finetuning-cancel) | 立即取消微調作業 |
| [x openai finetuning event](#x-openai-finetuning-event) | 列出微調事件 |


### x openai finetuning ls

列出組織微調作業


- **Usage**:

```sh
x openai finetuning ls
```

### x openai finetuning create

創建一個微調作業


- **Usage**:

```sh
x openai finetuning create
```

### x openai finetuning retrieve

獲取有關微調作業的信息


- **Usage**:

```sh
x openai finetuning retrieve <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微調作業的ID |


### x openai finetuning cancel

立即取消微調作業


- **Usage**:

```sh
x openai finetuning cancel <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微調作業的ID |


### x openai finetuning event

列出微調事件


- **Usage**:

```sh
x openai finetuning event <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微調作業的ID |
