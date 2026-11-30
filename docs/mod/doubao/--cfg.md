---
url: /mod/doubao/--cfg.md
---
# x doubao --cfg

配置管理，可管理 apikey、請求模型等配置

## Examples

設置默認使用 doubao-seed-evolving 模型

```sh
x doubao --cfg model="doubao-seed-evolving"
```

輸出 doubao 模組的當前配置

```sh
x doubao --cfg cat
```

## Usage

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x doubao --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x doubao --cfg cat
```