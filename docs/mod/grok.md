---
url: /mod/grok.md
---
# x grok

使用 xAI grok 模型


::: tip
- 獲取 xAI API Key: https://console.x.ai/team/default/api-keys
- 交互環境中可使用 `x grok init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x grok --cfg apikey=<apikey>` 添加私人令牌
- 該模組功能還處於公開實驗階段，有問題歡迎提 issue 反饋
:::


## Examples

測試使用 xAI 的 grok 模型

```sh
@grok "What is the history of the Great Wall?"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x grok init](/mod/grok/init.md) | 使用交互模式初始化配置 |
| [x grok --cfg](/mod/grok/--cfg.md) | 配置管理，可管理 apikey、請求模型等配置 |
| [x grok --cur](/mod/grok/--cur.md) | 當前會話默認值管理 |
| [x grok model](/mod/grok/model.md) | 模型查看與管理 |
