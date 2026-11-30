---
url: /mod/telegram/bot.md
---
# x telegram bot

使用 Telegram 羣機器人發送消息

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x telegram bot send](#x-telegram-bot-send) | 使用 Telegram 羣機器人發送消息 |
| [x telegram bot service](#x-telegram-bot-service) | 管理網關服務 |
| [x telegram bot data](#x-telegram-bot-data) | 管理 Telegram 機器人數據文件 |


### x telegram bot send

使用 Telegram 羣機器人發送消息


- **Examples**:

發送文本消息到 Telegram 羣

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

發送文本消息到 Telegram 頻道

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

發送文本消息並保存到數據文件

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

發送 a.png 圖片到 Telegram 羣

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x telegram bot send --text](#x-telegram-bot-send-text) | 發送文本消息 |
| [x telegram bot send --raw](#x-telegram-bot-send-raw) | 發送原始的 JSON 數據 |
| [x telegram bot send --contact](#x-telegram-bot-send-contact) | 發送電話聯繫人 |
| [x telegram bot send --dice](#x-telegram-bot-send-dice) | 發送一個顯示隨機值的動態表情 |
| [x telegram bot send --location](#x-telegram-bot-send-location) | 發送地圖位置 |
| [x telegram bot send --venue](#x-telegram-bot-send-venue) | 發送帶有地點描述的地圖位置 |
| [x telegram bot send --poll](#x-telegram-bot-send-poll) | 發送投票消息 |
| [x telegram bot send --stop_poll](#x-telegram-bot-send-stop-poll) | 停止已發起的投票 |
| [x telegram bot send --image](#x-telegram-bot-send-image) | 發送圖片消息 |
| [x telegram bot send --file](#x-telegram-bot-send-file) | 發送常規文件 |
| [x telegram bot send --video_note](#x-telegram-bot-send-video-note) | 發送視頻筆記消息 |
| [x telegram bot send --video](#x-telegram-bot-send-video) | 發送視頻消息 |
| [x telegram bot send --audio](#x-telegram-bot-send-audio) | 發送音頻消息 |
| [x telegram bot send --voice](#x-telegram-bot-send-voice) | 發送語音消息 |
| [x telegram bot send --animation](#x-telegram-bot-send-animation) | 發送動畫消息（無聲音的 GIF 或 H.264/MPEG-4 AVC 視頻） |


### x telegram bot send --text

發送文本消息


- **Examples**:

發送文本消息到 Telegram 羣

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

發送文本消息到 Telegram 羣

```sh
x telegram bot send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

發送文本消息到 Telegram 頻道

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

發送文本消息並保存到數據文件

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Usage**:

```sh
x telegram bot send --text [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文本消息內容 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--pipe`, `-p` | 指定獲取 pipe 進來的內容 |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x telegram bot send --raw

發送原始的 JSON 數據


- **Examples**:

發送文本消息到 Telegram 羣

```sh
x telegram bot send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Usage**:

```sh
x telegram bot send --raw [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發送的原始 JSON 消息內容，可以使用 "-" 從標準輸入讀取 JSON 數據 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--msg_type` | 消息類型 |
| `--token` | 指定羣機器人發送消息所用的 token |


### x telegram bot send --contact

發送電話聯繫人


- **Examples**:

發送電話聯繫人到 Telegram 羣

```sh
x telegram bot send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Usage**:

```sh
x telegram bot send --contact [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--phone_number` | 聯繫人的電話號碼 |
| `--first_name` | 聯繫人的姓氏 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x telegram bot send --dice

發送一個顯示隨機值的動態表情


- **Examples**:

發送一個顯示隨機值的動態表情

```sh
x telegram bot send --dice --chatid "-967810017"
```

- **Usage**:

```sh
x telegram bot send --dice [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x telegram bot send --location

發送地圖位置


- **Examples**:

發送緯度座標為 52，經度座標為 53 的地圖位置信息到 Telegram 羣

```sh
x telegram bot send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Usage**:

```sh
x telegram bot send --location [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--latitude` | 該位置所處的緯度 |
| `--longitude` | 該位置所處的經度 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x telegram bot send --venue

發送帶有地點描述的地圖位置


- **Examples**:

發送帶有場所描述信息的位置到 Telegram 羣

```sh
x telegram bot send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Usage**:

```sh
x telegram bot send --venue [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--title` | 該位置的名稱 |
| `--address` | 該位置的詳細地址 |
| `--latitude` | 該位置所處的緯度 |
| `--longitude` | 該位置所處的經度 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x telegram bot send --poll

發送投票消息


- **Examples**:

發送投票消息到 Telegram 羣

```sh
x telegram bot send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Usage**:

```sh
x telegram bot send --poll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--question` | 投票的問題（1-300字） |
| `--options` | 一個包含 2 到 10 個答案選項的列表 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x telegram bot send --stop_poll

停止已發起的投票


- **Usage**:

```sh
x telegram bot send --stop_poll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--message_id` | 帶有投票消息的 ID |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x telegram bot send --image

發送圖片消息


- **Examples**:

發送 a.png 圖片到 Telegram 羣

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

發送圖片並保存到數據文件

```sh
x telegram bot send --image --chatid "-967810017" --fp --file_path ./a.png
```

- **Usage**:

```sh
x telegram bot send --image [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | 文件路徑 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x telegram bot send --file

發送常規文件


- **Examples**:

發送 a.txt 文件到 Telegram 羣

```sh
x telegram bot send --file --chatid "-967810017" --file_path ./a.txt
```

發送文件並保存到數據文件

```sh
x telegram bot send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Usage**:

```sh
x telegram bot send --file [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | 文件路徑 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x telegram bot send --video_note

發送視頻筆記消息


- **Examples**:

發送 a.mp4 視頻筆記到 Telegram group

```sh
x telegram bot send --video_note --chatid "-967810017" --file_path ./a.mp4
```

發送視頻筆記並保存到數據文件

```sh
x telegram bot send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram bot send --video_note [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | 文件路徑 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x telegram bot send --video

發送視頻消息


- **Examples**:

發送 a.mp4 視頻到 Telegram 羣

```sh
x telegram bot send --video --chatid "-967810017" --file_path ./a.mp4
```

發送視頻並保存到數據文件

```sh
x telegram bot send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram bot send --video [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | 文件路徑 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x telegram bot send --audio

發送音頻消息


- **Examples**:

發送 a.mp4 音頻到 Telegram 羣

```sh
x telegram bot send --audio --chatid "-967810017" --file_path ./a.mp4
```

發送音頻並保存到數據文件

```sh
x telegram bot send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram bot send --audio [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | 文件路徑 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x telegram bot send --voice

發送語音消息


- **Examples**:

發送 a.mp4 語音到 Telegram 羣

```sh
x telegram bot send voice --chatid "-967810017" --file_path ./a.mp4
```

發送語音並保存到數據文件

```sh
x telegram bot send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram bot send --voice [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | 文件路徑 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x telegram bot send --animation

發送動畫消息（無聲音的 GIF 或 H.264/MPEG-4 AVC 視頻）


- **Examples**:

發送 a.gif 動畫文件到 Telegram 羣

```sh
x telegram bot send --animation --chatid "-967810017" --file_path ./a.gif
```

發送動畫並保存到數據文件

```sh
x telegram bot send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Usage**:

```sh
x telegram bot send --animation [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | 文件路徑 |
| `--chatid` | 羣 ID 或頻道用户名（格式為 @頻道用户名） |
| `--token` | 指定羣機器人發送消息所用的 token |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x telegram bot service

管理網關服務


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x telegram bot service start](#x-telegram-bot-service-start) | 啓動網關服務 |
| [x telegram bot service stop](#x-telegram-bot-service-stop) | 停止網關服務 |
| [x telegram bot service status](#x-telegram-bot-service-status) | 查看網關服務 |
| [x telegram bot service log](#x-telegram-bot-service-log) | 查看網關服務日誌 |


### x telegram bot service start

啓動網關服務


- **Usage**:

```sh
x telegram bot service start
```

### x telegram bot service stop

停止網關服務


- **Usage**:

```sh
x telegram bot service stop
```

### x telegram bot service status

查看網關服務


- **Usage**:

```sh
x telegram bot service status
```

### x telegram bot service log

查看網關服務日誌


- **Usage**:

```sh
x telegram bot service log
```

### x telegram bot data

管理 Telegram 機器人數據文件


- **Examples**:

查看指定會話的數據文件路徑

```sh
x telegram bot data which <chat_id>
```

輸出已發送的消息記錄

```sh
x telegram bot data get <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x telegram bot data get](#x-telegram-bot-data-get) | 輸出已發送的消息記錄 |


### x telegram bot data get

輸出已發送的消息記錄


- **Examples**:

輸出該會話已發送的消息記錄

```sh
x telegram bot data get <chat_id>
```

- **Usage**:

```sh
x telegram bot data get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 會話 ID |
