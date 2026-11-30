---
url: /mod/hn/cfg.md
---
# x hn cfg

配置管理，可管理數據存放時間，數據位置和代理等信息

## Usage

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x hn cfg cat](#x-hn-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x hn cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x hn cfg clear
```

### x hn cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x hn cfg cat
```