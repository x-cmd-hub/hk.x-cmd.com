---
url: /mod/webtop/--cfg.md
---
# x webtop --cfg

配置管理

## Examples

配置默認使用的 ubuntu 系統環境和 kde 桌面環境

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

查看所有配置項

```sh
x webtop --cfg cat
```

## Usage

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | 輸出配置項 |
| [x webtop --cfg set](#x-webtop-cfg-set) | 設置 webtop 容器的啓動配置 |
| [x webtop --cfg get](#x-webtop-cfg-get) | 輸出 webtop 配置 |


### x webtop --cfg cat

輸出配置項


- **Usage**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

設置 webtop 容器的啓動配置


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | 系統環境 |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | 桌面環境 |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | 時區 |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | 區域（用於控制默認語言） |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | HTTP 基本身份驗證用户名（默認為 abc） |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | HTTP 基本身份驗證密碼（默認為 abc。如果未設置，則不會進行身份驗證） |


### x webtop --cfg set os=

系統環境


- **Usage**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

桌面環境


- **Usage**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

時區


- **Usage**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

區域（用於控制默認語言）


- **Usage**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

HTTP 基本身份驗證用户名（默認為 abc）


- **Usage**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

HTTP 基本身份驗證密碼（默認為 abc。如果未設置，則不會進行身份驗證）


- **Usage**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

輸出 webtop 配置


- **Usage**:

```sh
x webtop --cfg|cfg get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 配置名<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
