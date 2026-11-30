---
url: /mod/feishu/--cfg.md
---
# x feishu --cfg

飛書配置管理


::: info
飛書羣機器人 webhook url 獲取指引: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## Examples

添加 webhook url, 進行默認初始化

```sh
x feishu --cfg webhook=<webhook_url>
```

## Usage

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | `webhook=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | 設置飛書配置 |
| [x feishu --cfg get](#x-feishu-cfg-get) | 輸出飛書配置 |


### x feishu --cfg set

設置飛書配置


- **Usage**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `webhook=` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | webhook url |


### x feishu --cfg set webhook=

webhook url


- **Usage**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

輸出飛書配置


- **Usage**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 配置名. 空輸出所有<br>`webhook` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
