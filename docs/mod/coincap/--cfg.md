---
url: /mod/coincap/--cfg.md
---
# x coincap --cfg

配置管理，可管理 apikey、請求默認代理等配置


::: info
- apikey: 設置 CoinCap Key 的 API 密鑰
- proxy: 為 API 請求設置網絡代理
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | 輸出配置項 |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | 私人令牌 |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | 代理配置 |
| [x coincap --cfg set](#x-coincap-cfg-set) | 設置 CoinCap 配置 |


### x coincap --cfg cat

輸出配置項


- **Usage**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

私人令牌


- **Usage**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

代理配置


- **Usage**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

設置 CoinCap 配置


- **Usage**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | set proxy |


### x coincap --cfg set apikey=

apikey


- **Usage**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

set proxy


- **Usage**:

```sh
x coincap --cfg set proxy=
```