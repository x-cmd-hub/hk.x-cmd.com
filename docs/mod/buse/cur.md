---
url: /mod/buse/cur.md
---
# x buse cur

管理 buse 模組的當前會話默認值

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x buse cur set](#x-buse-cur-set) | 設置 buse 模組使用的會話默認值 |


### x buse cur set

設置 buse 模組使用的會話默認值


- **Usage**:

```sh
x buse cur|--cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x buse cur set model=](#x-buse-cur-set-model) | 指定要使用的模型 |
| [x buse cur set headless=](#x-buse-cur-set-headless) | 啓用或禁用瀏覽器無頭模式 |
| [x buse cur set mcp=](#x-buse-cur-set-mcp) | 啓用或禁用 MCP 服務模式 |


### x buse cur set model=

指定要使用的模型


- **Usage**:

```sh
x buse cur|--cur set model=
```

### x buse cur set headless=

啓用或禁用瀏覽器無頭模式


- **Usage**:

```sh
x buse cur|--cur set headless=
```

### x buse cur set mcp=

啓用或禁用 MCP 服務模式


- **Usage**:

```sh
x buse cur|--cur set mcp=
```