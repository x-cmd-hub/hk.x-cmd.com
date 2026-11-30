---
url: /mod/mistral.md
---
# x mistral

使用 Mistral 提供的 AI 服務


::: tip
- mistral 私人令牌獲取: mistral: https://console.mistral.ai/api-keys/
- 交互環境中可使用 `x mistral init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x mistral --cfg apikey=<apikey>` 添加私人令牌
:::


## Examples

把文件內容翻譯為中文

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

把文件內容翻譯為中文 （使用 alias 的方式）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

列出所有模型

```sh
x mistral model ls
```
## 介紹

mistral 模組是 Mistral 大模型的命令列客户端工具，由 x-cmd 驅動，主要使用 posix shell, awk 和 curl 來實現。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mistral init](/mod/mistral/init.md) | 使用交互模式初始化配置 |
| [x mistral --cur](/mod/mistral/--cur.md) | 當前會話默認值管理 |
| [x mistral --cfg](/mod/mistral/--cfg.md) | 配置管理，可管理 apikey、請求默認代理等配置 |
| [x mistral chat](/mod/mistral/chat.md) | 與 mistral 對話 |
| [x mistral model](/mod/mistral/model.md) | 模型查看與管理 |
