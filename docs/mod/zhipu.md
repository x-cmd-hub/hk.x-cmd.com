---
url: /mod/zhipu.md
---
# x zhipu

使用智譜 AI 模型


::: tip
- 智譜官網: https://bigmodel.cn
- 獲取智譜 API Key: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- 交互環境中可使用 `x zhipu init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x zhipu --cfg apikey=<apikey>` 添加私人令牌
:::


## Examples

測試使用智譜 AI 的模型

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x zhipu init](/mod/zhipu/init.md) | 使用交互模式初始化配置 |
| [x zhipu --cfg](/mod/zhipu/--cfg.md) | 配置管理，可管理 apikey、請求模型等配置 |
| [x zhipu --cur](/mod/zhipu/--cur.md) | 當前會話默認值管理 |
