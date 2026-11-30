---
url: /mod/weixin.md
---
# x weixin

使用 x weixin 向微信 clawbot 機器人發送消息。首次使用需要掃碼登錄。


::: tip
- 交互環境中可使用 `x weixin login` 進行掃碼登錄，憑證將保存到本地
- 亦可運行命令 `x weixin --cfg bot_token=<bot_token>` 直接設置機器人 token
:::


## Examples

掃碼登錄微信

```sh
x weixin login
```

啓動消息監聽

```sh
x weixin listen poll
```

發送文本消息到微信機器人

```sh
x weixin send --text "Hello from WeChat bot"
```

發送圖片到微信機器人

```sh
x weixin send --image /path/to/image.jpg
```

發送文件到微信機器人

```sh
x weixin send --file /path/to/file.pdf
```

啓動交互式指令模式，將收到的消息作為命令執行並返回結果

```sh
x weixin react --runner repl
```

解析最近 10 條消息記錄（含媒體下載解密）

```sh
x weixin parse 1:10
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin bot](/mod/weixin/bot.md) | 微信機器人功能 |
| [x weixin send](/mod/weixin/send.md) | 發送消息到微信機器人 ('x weixin bot send' 的短名) |
| [x weixin login](/mod/weixin/login.md) | 掃碼登錄微信 |
| [x weixin listen](/mod/weixin/listen.md) | 長輪詢監聽微信消息 |
| [x weixin parse](/mod/weixin/parse.md) | 解析微信消息數據，自動下載並解密媒體文件 |
| [x weixin react](/mod/weixin/react.md) | 監聽微信消息，根據指定模式自動回覆消息 |
| [x weixin --cur](/mod/weixin/--cur.md) | 當前會話默認值管理 |
| [x weixin --cfg](/mod/weixin/--cfg.md) | 微信配置管理 |
