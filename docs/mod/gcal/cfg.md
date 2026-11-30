---
url: /mod/gcal/cfg.md
---
# x gcal cfg

管理配置文件和偏好設置，例如國家代碼和日曆類型

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x gcal cfg cat](#x-gcal-cfg-cat) | 獲取當前會話設置的所有默認值 |
| [x gcal cfg set](#x-gcal-cfg-set) | 設置當前會話的默認值，包括國家碼和日曆類型 |


### x gcal cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

設置當前會話的默認值，包括國家碼和日曆類型


- **Usage**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | 節假日日曆的默認國家碼 |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | 日曆格式類型 |


### x gcal cfg set cc=

節假日日曆的默認國家碼


- **Usage**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

日曆格式類型


- **Usage**:

```sh
x gcal cfg|--cfg set type=
```