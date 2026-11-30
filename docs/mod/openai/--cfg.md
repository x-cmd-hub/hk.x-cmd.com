---
url: /mod/openai/--cfg.md
---
# x openai --cfg

配置管理，可管理 apikey、請求默認代理等配置


::: info
- apikey: 設置 OpenAI Key 的 API 密鑰
- model: 設置 OpenAI AI 的模型
- maxtoken: 設置 GPT 的最大 token 值，非必需
- proxy: 為 API 請求設置網絡代理
:::


## Examples

設置默認使用 gpt-5.1 模型

```sh
x openai --cfg model="gpt-5.1"
```

輸出 openai 模組的當前配置

```sh
x openai --cfg cat
```

## Usage

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x openai --cfg cat](#x-openai-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x openai --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x openai --cfg cat
```