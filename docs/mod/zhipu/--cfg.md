---
url: /mod/zhipu/--cfg.md
---
# x zhipu --cfg

配置管理，可管理 apikey、請求模型等配置

## Usage

```sh
x zhipu --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x zhipu --cfg clear](#x-zhipu-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x zhipu --cfg cat](#x-zhipu-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x zhipu --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x zhipu --cfg clear
```

### x zhipu --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x zhipu --cfg cat
```