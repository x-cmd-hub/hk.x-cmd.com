---
url: /mod/kimi/--cfg.md
---
# x kimi --cfg

配置管理，可管理 apikey、請求默認代理等配置

## Examples

輸出 kimi 模組的當前配置

```sh
x kimi --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | 輸出配置項 |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | 私人令牌 |
| [x kimi --cfg model=](#x-kimi-cfg-model) | 模型選擇（默認 kimi-for-code） |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | 最大 token 值，非必需 |
| [x kimi --cfg set](#x-kimi-cfg-set) | 設置 kimi code 配置 |


### x kimi --cfg cat

輸出配置項


- **Usage**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

私人令牌


- **Usage**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

模型選擇（默認 kimi-for-code）


- **Usage**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

最大 token 值，非必需


- **Usage**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

設置 kimi code 配置


- **Usage**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | 模型選擇（默認 kimi-for-code） |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | 最大 token 值，非必需 |


### x kimi --cfg set apikey=

apikey


- **Usage**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

模型選擇（默認 kimi-for-code）


- **Usage**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

最大 token 值，非必需


- **Usage**:

```sh
x kimi --cfg|cfg set maxtoken=
```