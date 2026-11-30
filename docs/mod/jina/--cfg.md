---
url: /mod/jina/--cfg.md
---
# x jina --cfg

配置管理，可管理 apikey、請求默認代理等配置

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | 輸出配置項 |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | 私人令牌 |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Embedding 模型選擇 |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | 信息檢索模型選擇 |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | 代理配置 |
| [x jina --cfg set](#x-jina-cfg-set) | 設置 jina 配置 |
| [x jina --cfg rm](#x-jina-cfg-rm) | 刪除指定配置項 |


### x jina --cfg cat

輸出配置項


- **Usage**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

私人令牌


- **Usage**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Embedding 模型選擇


- **Usage**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

信息檢索模型選擇


- **Usage**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

代理配置


- **Usage**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

設置 jina 配置


- **Usage**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | apikey |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Embedding 模型選擇 |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | 信息檢索模型選擇 |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | set proxy |


### x jina --cfg set apikey=

apikey


- **Usage**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Embedding 模型選擇


- **Usage**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

信息檢索模型選擇


- **Usage**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

set proxy


- **Usage**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

刪除指定配置項


- **Usage**:

```sh
x jina --cfg|cfg rm
```