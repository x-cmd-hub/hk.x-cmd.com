---
url: /mod/doubao.md
---
# x doubao

通過火山方舟平台，接入豆包大模型


::: tip
- 官網：https://www.volcengine.com/product/doubao
- 獲取 Doubao API Key： https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- 交互環境中可使用 `x doubao init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x doubao --cfg apikey=<apikey>` 添加私人令牌
:::


## Examples

測試使用 Doubao 大模型

```sh
@doubao "What is the history of the Great Wall?"
```

測試使用 Doubao 的 doubao-seed-1-8-251228 模型

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x doubao init](/mod/doubao/init.md) | 使用交互模式初始化配置 |
| [x doubao --cfg](/mod/doubao/--cfg.md) | 配置管理，可管理 apikey、請求模型等配置 |
| [x doubao --cur](/mod/doubao/--cur.md) | 當前會話默認值管理 |
