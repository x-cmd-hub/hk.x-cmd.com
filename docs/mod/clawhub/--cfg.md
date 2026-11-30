---
url: /mod/clawhub/--cfg.md
---
# x clawhub --cfg

管理配置項（查看/設置/刪除）

## Examples

輸出 clawhub 模組的當前配置

```sh
x clawhub --cfg cat
```

切換回主站地址（鏡像站同步不及時時可用）

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## Usage

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x clawhub --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x clawhub --cfg cat
```