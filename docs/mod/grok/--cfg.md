---
url: /mod/grok/--cfg.md
---
# x grok --cfg

配置管理，可管理 apikey、請求模型等配置

## Usage

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x grok --cfg cat](#x-grok-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x grok --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x grok --cfg cat
```