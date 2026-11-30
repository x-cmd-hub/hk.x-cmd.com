---
url: /mod/deepseek.md
---
# x deepseek

使用 DeepSeek AI 模型


::: tip
- 獲取 DeepSeek API Key: https://platform.deepseek.com/api-keys
- 交互環境中可使用 `x deepseek init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x deepseek --cfg apikey=<apikey>` 添加私人令牌
:::


## Examples

測試使用 DeepSeek 的 V3 模型

```sh
@ds "What is the history of the Great Wall?"
```

測試使用 DeepSeek 的推理模型

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x deepseek init](/mod/deepseek/init.md) | 使用交互模式初始化配置 |
| [x deepseek --cfg](/mod/deepseek/--cfg.md) | 配置管理，可管理 apikey、請求模型等配置 |
| [x deepseek --cur](/mod/deepseek/--cur.md) | 當前會話默認值管理 |
| [x deepseek b](/mod/deepseek/b.md) | 獲取用户當前餘額 |
