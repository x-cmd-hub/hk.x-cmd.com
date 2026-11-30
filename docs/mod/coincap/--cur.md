---
url: /mod/coincap/--cur.md
---
# x coincap --cur

當前會話默認值管理


::: info
- apikey: 設置 Gemini Key 的 API 密鑰
- proxy: 為 API 請求設置網絡代理
:::


## Usage

```sh
x coincap --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x coincap --cur clear](#x-coincap-cur-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |


### x coincap --cur clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x coincap --cur clear
```