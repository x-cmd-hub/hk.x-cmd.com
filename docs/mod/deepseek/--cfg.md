---
url: /mod/deepseek/--cfg.md
---
# x deepseek --cfg

配置管理，可管理 apikey、請求模型等配置

## Examples

設置默認使用 deepseek-reasoner 模型

```sh
x deepseek --cfg model="deepseek-reasoner"
```

輸出 deepseek 模組的當前配置

```sh
x deepseek --cfg cat
```

## Usage

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x deepseek --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x deepseek --cfg cat
```