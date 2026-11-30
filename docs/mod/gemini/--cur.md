---
url: /mod/gemini/--cur.md
---
# x gemini --cur

當前會話默認值管理


::: info
- apikey: 設置 Gemini Key 的 API 密鑰
- model: 設置 Gemini AI 的模型
- endpoint: 設置端點，非必需
- proxy: 為 API 請求設置網絡代理
:::


## Usage

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | 清除當前會話設置的默認值, 恢復為配置記錄默認值 |


### x gemini --cur clear

清除當前會話設置的默認值, 恢復為配置記錄默認值


- **Usage**:

```sh
x gemini --cur clear
```