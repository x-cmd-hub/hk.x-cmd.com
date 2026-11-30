---
url: /mod/lms/--cfg.md
---
# x lms --cfg

配置管理

## Usage

```sh
x lms --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` &#124; `maxtoken=` &#124; `temperature=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lms --cfg clear](#x-lms-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x lms --cfg cat](#x-lms-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x lms --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x lms --cfg clear
```

### x lms --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x lms --cfg cat
```