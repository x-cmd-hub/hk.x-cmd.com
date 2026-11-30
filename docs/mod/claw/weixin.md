---
url: /mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

微信消息查詢工具

## Examples

場景: 向 chatid 為 mychatid 的微信對話發送文本消息

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

場景: 批量回顧 chatid 為 mychatid 的第 100 到 200 行消息

```sh
x claw weixin get-msg mychatid 100:200
```

場景: 處理完前 100 條後，更新該 chatid 的已讀位置避免重複

```sh
x claw weixin update-offset mychatid 100
```

場景: 獲取指定 chatid 的未讀數量，用於決定是否啓動 Agent

```sh
x claw weixin unread-count mychatid
```

場景: 條件讀取——檢測到有未讀時才獲取內容（has-unread 靠 exit code 0/1 判斷）

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | 發送文本/圖片/文件/視頻消息。注意：當前底層 `x weixin bot send` 尚不支持 `--chatid`，因此所有消息仍由單一微信賬户發出；`--chatid` 僅用於 claw 內部按聊天隔離已發送記錄。 |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | 獲取指定 chatid 的已發送消息記錄 |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | 按行號範圍獲取消息 |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | 顯示未讀消息數量（stdout 輸出數字） |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | 顯示最新所有未讀的消息 |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | 檢查是否有未讀消息。返回退出碼 0 表示有未讀，1 表示無未讀。不輸出任何內容到 stdout，需在腳本中用 if 或 &&/&#124;&#124; 消費 exit code。 |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | 更新已讀位置到指定行號，標記該行及之前的消息為已讀 |


### x claw weixin send

發送文本/圖片/文件/視頻消息。注意：當前底層 `x weixin bot send` 尚不支持 `--chatid`，因此所有消息仍由單一微信賬户發出；`--chatid` 僅用於 claw 內部按聊天隔離已發送記錄。


- **Examples**:

發送文本消息（--chatid 僅用於 claw 內部記錄隔離）

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

發送圖片消息（--chatid 僅用於 claw 內部記錄隔離）

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

發送文件消息（--chatid 僅用於 claw 內部記錄隔離）

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

發送視頻消息（--chatid 僅用於 claw 內部記錄隔離）

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | 發送文本消息到指定會話 |
| [x claw weixin send --image](#x-claw-weixin-send-image) | 發送圖片消息到指定會話 |
| [x claw weixin send --file](#x-claw-weixin-send-file) | 發送文件到指定會話 |
| [x claw weixin send --video](#x-claw-weixin-send-video) | 發送視頻消息到指定會話 |


### x claw weixin send --text

發送文本消息到指定會話


- **Examples**:

發送文本消息到指定會話

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **Usage**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文本消息內容 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | 微信 chatid |


### x claw weixin send --image

發送圖片消息到指定會話


- **Examples**:

發送圖片消息到指定會話

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **Usage**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 圖片文件路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | 微信 chatid |


### x claw weixin send --file

發送文件到指定會話


- **Examples**:

發送文件到指定會話

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **Usage**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | 微信 chatid |


### x claw weixin send --video

發送視頻消息到指定會話


- **Examples**:

發送視頻消息到指定會話

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Usage**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 視頻文件路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | 微信 chatid |


### x claw weixin get-sent

獲取指定 chatid 的已發送消息記錄


- **Usage**:

```sh
x claw weixin get-sent <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微信 chatid |


### x claw weixin get-msg

按行號範圍獲取消息


- **Usage**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微信 chatid |
| `#2` | 行號範圍（如 100:200）或起始行號 |
| `#3` | 結束行號（可選，與起始行號一起使用） |


### x claw weixin unread-count

顯示未讀消息數量（stdout 輸出數字）


- **Usage**:

```sh
x claw weixin unread-count <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微信 chatid |


### x claw weixin recent-msg

顯示最新所有未讀的消息


- **Usage**:

```sh
x claw weixin recent-msg <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微信 chatid |


### x claw weixin has-unread

檢查是否有未讀消息。返回退出碼 0 表示有未讀，1 表示無未讀。不輸出任何內容到 stdout，需在腳本中用 if 或 &&/&#124;&#124; 消費 exit code。


- **Examples**:

場景: 輪詢檢測到有未讀時才讀取，避免空跑

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **Usage**:

```sh
x claw weixin has-unread <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微信 chatid |


### x claw weixin update-offset

更新已讀位置到指定行號，標記該行及之前的消息為已讀


- **Examples**:

場景: 標記該 chatid 前 100 條為已讀，下次從 101 開始

```sh
x claw weixin update-offset mychatid 100
```

- **Usage**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 微信 chatid |
| `#2` | 要更新到的行號 |
