---
url: /mod/moonshot/--cfg.md
---
# x moonshot --cfg

配置管理，可管理 apikey、請求默認代理等配置

## Examples

設置默認使用 kimi-k2-0711-preview  模型

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

輸出 moonshot 模組的當前配置

```sh
x moonshot --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | 輸出配置項 |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | 私人令牌 |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | 模型選擇（默認 kimi-latest） |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | 最大 token 值，非必需 |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | 設置 moonshot 配置 |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | 刪除指定配置項 |


### x moonshot --cfg cat

輸出配置項


- **Usage**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

私人令牌


- **Usage**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

模型選擇（默認 kimi-latest）


- **Usage**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

最大 token 值，非必需


- **Usage**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

設置 moonshot 配置


- **Usage**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | 模型選擇（默認 kimi-latest） |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | 最大 token 值，非必需 |


### x moonshot --cfg set apikey=

apikey


- **Usage**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

模型選擇（默認 kimi-latest）


- **Usage**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

最大 token 值，非必需


- **Usage**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

刪除指定配置項


- **Usage**:

```sh
x moonshot --cfg|cfg rm
```