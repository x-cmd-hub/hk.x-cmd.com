---
url: /mod/gemini/--cfg.md
---
# x gemini --cfg

配置管理，可管理 apikey、請求默認代理等配置


::: info
- apikey: 設置 gemini Key 的 API 密鑰
- model: 設置 gemini AI 的模型
- temperature: 設置 gemini AI 生成文本的隨機性
- proxy: 為 API 請求設置網絡代理
:::


## Examples

設置默認使用 gemini-3-pro-preview 模型

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

輸出 gemini 模組的當前配置

```sh
x gemini --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | 輸出配置項 |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | 私人令牌 |
| [x gemini --cfg model=](#x-gemini-cfg-model) | 模型選擇 |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | 代理配置 |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | API 訪問端點. [默認: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | 設置 gemini 配置 |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | 刪除指定配置項 |


### x gemini --cfg cat

輸出配置項


- **Usage**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

私人令牌


- **Usage**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

模型選擇


- **Usage**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

代理配置


- **Usage**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

API 訪問端點. [默認: https://generativelanguage.googleapis.com]


- **Usage**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

設置 gemini 配置


- **Usage**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | apikey |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | 模型選擇 |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | set proxy |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | API 訪問端點. [默認: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

apikey


- **Usage**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

模型選擇


- **Usage**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

set proxy


- **Usage**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

API 訪問端點. [默認: https://generativelanguage.googleapis.com]


- **Usage**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

刪除指定配置項


- **Usage**:

```sh
x gemini --cfg rm
```