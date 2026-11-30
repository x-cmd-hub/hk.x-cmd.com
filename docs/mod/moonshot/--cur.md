---
url: /mod/moonshot/--cur.md
---
# x moonshot --cur

當前會話默認值管理


::: info
- apikey: 設置 moonshot Key 的 API 密鑰
- model: 設置 moonshot AI 的模型
- endpoint: 設置端點，非必需
- proxy: 為 API 請求設置網絡代理
:::


## Usage

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | 羅列當前會話設置的所有默認值 |


### x moonshot --cur clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

羅列當前會話設置的所有默認值


- **Usage**:

```sh
x moonshot --cur ls
```