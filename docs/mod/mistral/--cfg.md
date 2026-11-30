---
url: /mod/mistral/--cfg.md
---
# x mistral --cfg

配置管理，可管理 apikey、請求默認代理等配置

## Examples

設置默認使用 mistral-small 模型

```sh
x mistral --cfg model="mistral-small"
```

輸出 mistral 模組的當前配置

```sh
x mistral --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | 輸出配置項 |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | 私人令牌 |
| [x mistral --cfg model=](#x-mistral-cfg-model) | 模型選擇（默認 mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | 最大 token 值，非必需 |
| [x mistral --cfg set](#x-mistral-cfg-set) | 設置 mistral 配置 |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | 刪除指定配置項 |


### x mistral --cfg cat

輸出配置項


- **Usage**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

私人令牌


- **Usage**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

模型選擇（默認 mistral-pro）


- **Usage**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

最大 token 值，非必需


- **Usage**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

設置 mistral 配置


- **Usage**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | 模型選擇（默認 mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | 最大 token 值，非必需 |


### x mistral --cfg set apikey=

apikey


- **Usage**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

模型選擇（默認 mistral-pro）


- **Usage**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

最大 token 值，非必需


- **Usage**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

刪除指定配置項


- **Usage**:

```sh
x mistral --cfg rm
```