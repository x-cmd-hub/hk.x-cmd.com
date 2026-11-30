---
url: /mod/qywx/abot.md
---
# x qywx abot

使用企業微信智能機器人發送消息和管理監聽服務

## Examples

使用智能機器人發送文本消息

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

啓動智能機器人監聽服務

```sh
x qywx abot service start
```

查看指定會話的數據文件路徑

```sh
x qywx abot data which <chat_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | 使用企業微信智能機器人發送消息 |
| [x qywx abot service](#x-qywx-abot-service) | 管理智能機器人監聽服務 |
| [x qywx abot data](#x-qywx-abot-data) | 管理智能機器人數據文件 |


### x qywx abot send

使用企業微信智能機器人發送消息


- **Examples**:

發送文本消息到指定會話

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

發送圖片消息到指定會話

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

發送文件到指定會話

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | 發送文本消息 |
| [x qywx abot send --image](#x-qywx-abot-send-image) | 發送圖片消息 |
| [x qywx abot send --file](#x-qywx-abot-send-file) | 發送文件 |


### x qywx abot send --text

發送文本消息


- **Usage**:

```sh
x qywx abot send --text [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 會話 ID |
| `--chat_type` 0&#124;1&#124;2 | 會話類型。1：單聊；2：羣聊；0或不填：兼容 |


### x qywx abot send --image

發送圖片消息


- **Usage**:

```sh
x qywx abot send --image [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 會話 ID |
| `--chat_type` 0&#124;1&#124;2 | 會話類型。1：單聊；2：羣聊；0或不填：兼容 |


### x qywx abot send --file

發送文件


- **Usage**:

```sh
x qywx abot send --file [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 會話 ID |
| `--chat_type` 0&#124;1&#124;2 | 會話類型。1：單聊；2：羣聊；0或不填：兼容 |


### x qywx abot service

管理智能機器人監聽服務


- **Examples**:

啓動監聽服務

```sh
x qywx abot service start
```

停止監聽服務

```sh
x qywx abot service stop
```

查看服務狀態

```sh
x qywx abot service status
```

查看服務日誌

```sh
x qywx abot service log <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | 啓動智能機器人監聽服務 |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | 停止智能機器人監聽服務 |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | 重啓智能機器人監聽服務 |
| [x qywx abot service status](#x-qywx-abot-service-status) | 查看智能機器人監聽服務狀態 |
| [x qywx abot service log](#x-qywx-abot-service-log) | 查看智能機器人監聽服務日誌 |


### x qywx abot service start

啓動智能機器人監聽服務


- **Usage**:

```sh
x qywx abot service start
```

### x qywx abot service stop

停止智能機器人監聽服務


- **Usage**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

重啓智能機器人監聽服務


- **Usage**:

```sh
x qywx abot service restart
```

### x qywx abot service status

查看智能機器人監聽服務狀態


- **Usage**:

```sh
x qywx abot service status
```

### x qywx abot service log

查看智能機器人監聽服務日誌


- **Usage**:

```sh
x qywx abot service log
```

### x qywx abot data

管理智能機器人數據文件


- **Examples**:

查看指定會話的數據文件路徑

```sh
x qywx abot data which <chat_id>
```

- **Usage**:

```sh
x qywx abot data
```