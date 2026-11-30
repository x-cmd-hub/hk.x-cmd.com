---
url: /mod/buse/cfg.md
---
# x buse cfg

管理與 buse 模組相關的配置文件和偏好設置

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | 清除當前會話的所有默認值，並恢復為配置文件中的默認值 |
| [x buse cfg cat](#x-buse-cfg-cat) | 顯示當前會話中所有默認值 |
| [x buse cfg set](#x-buse-cfg-set) | 設置 buse 模組使用的會話默認值 |


### x buse cfg clear

清除當前會話的所有默認值，並恢復為配置文件中的默認值


- **Usage**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

顯示當前會話中所有默認值


- **Usage**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

設置 buse 模組使用的會話默認值


- **Usage**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | 指定要使用的模型 |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | 啓用或禁用瀏覽器無頭模式 |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | 啓用或禁用 MCP 服務模式 |


### x buse cfg set model=

指定要使用的模型


- **Usage**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

啓用或禁用瀏覽器無頭模式


- **Usage**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

啓用或禁用 MCP 服務模式


- **Usage**:

```sh
x buse cfg|--cfg set mcp=
```