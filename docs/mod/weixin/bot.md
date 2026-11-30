---
url: /mod/weixin/bot.md
---
# x weixin bot

微信機器人功能

## Examples

發送文本消息給微信機器人

```sh
x weixin bot send --text "Hello from WeChat bot"
```

發送圖片給微信機器人

```sh
x weixin bot send --image /path/to/image.jpg
```

發送文件給微信機器人

```sh
x weixin bot send --file /path/to/file.pdf
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | 發送消息到微信機器人 |
| [x weixin bot service](#x-weixin-bot-service) | 管理消息監聽服務 |
| [x weixin bot data](#x-weixin-bot-data) | 獲取微信機器人聊天數據 |


### x weixin bot send

發送消息到微信機器人


- **Examples**:

發送文本消息給微信機器人

```sh
x weixin send --text "Hello from WeChat bot"
```

發送圖片給微信機器人

```sh
x weixin send --image /path/to/image.jpg
```

發送文件給微信機器人

```sh
x weixin send --file /path/to/file.pdf
```

- **Usage**:

```sh
x weixin bot send
```

### x weixin bot service

管理消息監聽服務


- **Examples**:

示例: 啓動消息監聽服務

```sh
x weixin service start
```

示例: 停止消息監聽服務

```sh
x weixin service stop
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | 啓動消息監聽服務 |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | 停止消息監聽服務 |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | 重啓消息監聽服務 |
| [x weixin bot service status](#x-weixin-bot-service-status) | 查看消息監聽服務 |
| [x weixin bot service log](#x-weixin-bot-service-log) | 查看消息監聽服務日誌 |


### x weixin bot service start

啓動消息監聽服務


- **Usage**:

```sh
x weixin bot service start
```

### x weixin bot service stop

停止消息監聽服務


- **Usage**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

重啓消息監聽服務


- **Usage**:

```sh
x weixin bot service restart
```

### x weixin bot service status

查看消息監聽服務


- **Usage**:

```sh
x weixin bot service status
```

### x weixin bot service log

查看消息監聽服務日誌


- **Usage**:

```sh
x weixin bot service log
```

### x weixin bot data

獲取微信機器人聊天數據


- **Examples**:

查看數據文件路徑

```sh
x weixin bot data which
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | 查看數據文件路徑 |


### x weixin bot data which

查看數據文件路徑


- **Usage**:

```sh
x weixin bot data which
```