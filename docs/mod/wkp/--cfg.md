---
url: /mod/wkp/--cfg.md
---
# x wkp --cfg

配置管理，可管理代理、API 訪問端點配置


::: info
- proxy: 為 API 請求設置網絡代理
- endpoint: 設置 API 訪問端點，非必需
:::


## Usage

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | 獲取當前會話設置的所有默認值 |


### x wkp --cfg clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

獲取當前會話設置的所有默認值


- **Usage**:

```sh
x wkp --cfg cat
```