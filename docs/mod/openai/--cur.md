---
url: /mod/openai/--cur.md
---
# x openai --cur

當前會話默認值管理


::: info
- apikey: 設置 GPT 的 API 密鑰
- model: 設置 GPT 的模型
- maxtoken: 設置 GPT 的最大 token 值
- proxy: 為 API 請求設置網絡代理
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai --cur set](#x-openai-cur-set) | 設置 OpenAI 配置 |


### x openai --cur set

設置 OpenAI 配置


- **Usage**:

```sh
x openai --cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x openai --cur set apikey=](#x-openai-cur-set-apikey) | 私人令牌 |
| [x openai --cur set model=](#x-openai-cur-set-model) | 模型選擇 |
| [x openai --cur set proxy=](#x-openai-cur-set-proxy) | 代理配置 |
| [x openai --cur set maxtoken=](#x-openai-cur-set-maxtoken) | 最大 token 值，非必需 |
| [x openai --cur set endpoint=](#x-openai-cur-set-endpoint) | 設置 endpoint 信息的值 |


### x openai --cur set apikey=

私人令牌


- **Usage**:

```sh
x openai --cur set apikey=
```

### x openai --cur set model=

模型選擇


- **Usage**:

```sh
x openai --cur set model=
```

### x openai --cur set proxy=

代理配置


- **Usage**:

```sh
x openai --cur set proxy=
```

### x openai --cur set maxtoken=

最大 token 值，非必需


- **Usage**:

```sh
x openai --cur set maxtoken=
```

### x openai --cur set endpoint=

設置 endpoint 信息的值


- **Usage**:

```sh
x openai --cur set endpoint=
```