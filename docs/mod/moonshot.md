---
url: /mod/moonshot.md
---
# x moonshot

使用  Moonshot 提供的 AI 服務, moonshot 的大模型叫 kimi


::: tip
- moonshot 私人令牌獲取: https://platform.moonshot.cn/console/api-keys
- 交互環境中可使用 `x moonshot init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x moonshot --cfg apikey=<apikey>` 添加私人令牌
:::


## Examples

把文件內容翻譯為中文

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

把文件內容翻譯為中文 （使用 alias 的方式）

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

計算消耗的 tokens 數目

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

列出所有模型

```sh
x moonshot model ls
```
## 介紹

Moonshot 模組是 月之暗面大模型 kimi 的命令列工具，由 x-cmd 驅動，主要使用 posix shell, awk 和 curl 來實現。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot init](/mod/moonshot/init.md) | 使用交互模式初始化配置 |
| [x moonshot --cur](/mod/moonshot/--cur.md) | 當前會話默認值管理 |
| [x moonshot --cfg](/mod/moonshot/--cfg.md) | 配置管理，可管理 apikey、請求默認代理等配置 |
| [x moonshot chat](/mod/moonshot/chat.md) | 與 moonshot 對話 |
| [x moonshot file](/mod/moonshot/file.md) | 文件管理 |
| [x moonshot balance](/mod/moonshot/balance.md) | 賬號餘額查詢 |
| [x moonshot model](/mod/moonshot/model.md) | 模型查看與管理 |
