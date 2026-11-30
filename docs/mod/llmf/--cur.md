---
url: /mod/llmf/--cur.md
---
# x llmf --cur

當前會話默認值管理（臨時覆蓋，不持久化）

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf --cur set](#x-llmf-cur-set) | 設置當前會話的默認值 |


### x llmf --cur set

設置當前會話的默認值


- **Usage**:

```sh
x llmf --cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x llmf --cur set model=](#x-llmf-cur-set-model) | 設置默認模型 |
| [x llmf --cur set endpoint=](#x-llmf-cur-set-endpoint) | 設置 API 端點 |


### x llmf --cur set model=

設置默認模型


- **Usage**:

```sh
x llmf --cur set model=
```

### x llmf --cur set endpoint=

設置 API 端點


- **Usage**:

```sh
x llmf --cur set endpoint=
```