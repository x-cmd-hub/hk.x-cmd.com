---
url: /mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Telegram 消息查詢工具

## Examples

場景: 向 chatid 為 mychatid 的 Telegram 對話發送文本消息

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

場景: 批量回顧 chatid 為 mychatid 的第 100 到 200 行消息

```sh
x claw telegram get-msg mychatid 100:200
```

場景: 處理完前 100 條後，更新該 chatid 的已讀位置避免重複

```sh
x claw telegram update-offset mychatid 100
```

場景: 獲取指定 chatid 的未讀數量，用於決定是否啓動 Agent

```sh
x claw telegram unread-count mychatid
```

場景: 條件讀取——檢測到有未讀時才獲取內容（has-unread 靠 exit code 0/1 判斷）

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | 按行號範圍獲取消息 |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | 顯示未讀消息數量（stdout 輸出數字） |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | 顯示最新所有未讀的消息 |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | 檢查是否有未讀消息。返回退出碼 0 表示有未讀，1 表示無未讀。不輸出任何內容到 stdout，需在腳本中用 if 或 &&/&#124;&#124; 消費 exit code。 |
| [x claw telegram send](#x-claw-telegram-send) | 發送文本/圖片/文件/視頻消息 |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | 更新已讀位置到指定行號，標記該行及之前的消息為已讀 |


### x claw telegram get-msg

按行號範圍獲取消息


- **Usage**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |
| `#2` | 行號範圍（如 100:200）或起始行號 |
| `#3` | 結束行號（可選，與起始行號一起使用） |


### x claw telegram unread-count

顯示未讀消息數量（stdout 輸出數字）


- **Usage**:

```sh
x claw telegram unread-count <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram recent-msg

顯示最新所有未讀的消息


- **Usage**:

```sh
x claw telegram recent-msg <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram has-unread

檢查是否有未讀消息。返回退出碼 0 表示有未讀，1 表示無未讀。不輸出任何內容到 stdout，需在腳本中用 if 或 &&/&#124;&#124; 消費 exit code。


- **Examples**:

場景: 輪詢檢測到有未讀時才讀取，避免空跑

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **Usage**:

```sh
x claw telegram has-unread <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram send

發送文本/圖片/文件/視頻消息


- **Examples**:

發送文本消息到指定會話

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

發送圖片消息到指定會話

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

發送文件到指定會話

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

發送視頻消息到指定會話

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | 發送文本消息到指定會話 |
| [x claw telegram send --image](#x-claw-telegram-send-image) | 發送圖片消息到指定會話 |
| [x claw telegram send --file](#x-claw-telegram-send-file) | 發送文件到指定會話 |
| [x claw telegram send --video](#x-claw-telegram-send-video) | 發送視頻消息到指定會話 |


### x claw telegram send --text

發送文本消息到指定會話


- **Examples**:

發送文本消息到指定會話

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **Usage**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文本消息內容 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --image

發送圖片消息到指定會話


- **Examples**:

發送圖片消息到指定會話

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **Usage**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 圖片文件路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --file

發送文件到指定會話


- **Examples**:

發送文件到指定會話

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **Usage**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --video

發送視頻消息到指定會話


- **Examples**:

發送視頻消息到指定會話

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Usage**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 視頻文件路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram update-offset

更新已讀位置到指定行號，標記該行及之前的消息為已讀


- **Examples**:

場景: 標記該 chatid 前 100 條為已讀，下次從 101 開始

```sh
x claw telegram update-offset mychatid 100
```

- **Usage**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |
| `#2` | 要更新到的行號 |
