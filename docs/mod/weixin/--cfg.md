---
url: /mod/weixin/--cfg.md
---
# x weixin --cfg

微信配置管理


::: info
微信 iLink 機器人配置。QR 碼登錄後需要保存 bot_token、bot_id 和 user_id。
:::


## Examples

設置機器人配置

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## Usage

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | 設置微信配置 |
| [x weixin --cfg get](#x-weixin-cfg-get) | 輸出微信配置 |


### x weixin --cfg set

設置微信配置


- **Usage**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | 機器人 token（QR 登錄獲取） |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | 機器人 ID（QR 登錄獲取） |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | 用户 ID（QR 登錄獲取） |


### x weixin --cfg set bot_token=

機器人 token（QR 登錄獲取）


- **Usage**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

機器人 ID（QR 登錄獲取）


- **Usage**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

用户 ID（QR 登錄獲取）


- **Usage**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

輸出微信配置


- **Usage**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 配置名. 空輸出所有<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
