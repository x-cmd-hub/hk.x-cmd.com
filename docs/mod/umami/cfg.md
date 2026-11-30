---
url: /mod/umami/cfg.md
---
# x umami cfg

管理 umami 模組配置

## Usage

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | 輸出配置項 |
| [x umami cfg set](#x-umami-cfg-set) | 設置 Umami 模組配置 |


### x umami cfg cat

輸出配置項


- **Usage**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

設置 Umami 模組配置


- **Examples**:

設置訪問令牌

```sh
x umami cfg set token=<your-token>
```

設置令牌和端點

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

使用指定 profile 設置令牌

```sh
x umami cfg set token=<token> --profile myprofile
```

查看當前配置

```sh
x umami cfg cat
```

- **Usage**:

```sh
x umami cfg|--cfg set <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
