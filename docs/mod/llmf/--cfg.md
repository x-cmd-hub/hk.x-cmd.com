---
url: /mod/llmf/--cfg.md
---
# x llmf --cfg

配置管理，查看和修改持久化配置

## Usage

```sh
x llmf --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf --cfg clear](#x-llmf-cfg-clear) | 清除當前會話的自定義配置，恢復默認值 |
| [x llmf --cfg cat](#x-llmf-cfg-cat) | 查看當前所有配置項的值 |


### x llmf --cfg clear

清除當前會話的自定義配置，恢復默認值


- **Usage**:

```sh
x llmf --cfg clear
```

### x llmf --cfg cat

查看當前所有配置項的值


- **Usage**:

```sh
x llmf --cfg cat
```