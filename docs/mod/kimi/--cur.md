---
url: /mod/kimi/--cur.md
---
# x kimi --cur

當前會話默認值管理


::: info
- apikey: 設置 kimi code Key 的 API 密鑰
- model: 設置 kimi code AI 的模型
- endpoint: 設置端點，非必需
- proxy: 為 API 請求設置網絡代理
:::


## Usage

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x kimi --cur ls](#x-kimi-cur-ls) | 羅列當前會話設置的所有默認值 |


### x kimi --cur clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

羅列當前會話設置的所有默認值


- **Usage**:

```sh
x kimi --cur ls
```