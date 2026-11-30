---
url: /mod/mistral/--cur.md
---
# x mistral --cur

當前會話默認值管理


::: info
- apikey: 設置 mistral Key 的 API 密鑰
- model: 設置 mistral AI 的模型
- endpoint: 設置端點，非必需
- proxy: 為 API 請求設置網絡代理
:::


## Usage

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |
| [x mistral --cur ls](#x-mistral-cur-ls) | 羅列當前會話設置的所有默認值 |


### x mistral --cur clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

羅列當前會話設置的所有默認值


- **Usage**:

```sh
x mistral --cur ls
```