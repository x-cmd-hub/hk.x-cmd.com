---
url: /mod/feishu/bot.md
---
# x feishu bot

使用飛書羣機器人（webhook）發送消息

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | 使用飛書羣機器人（webhook）發送消息 |


### x feishu bot send

使用飛書羣機器人（webhook）發送消息


- **Examples**:

發送文本消息到飛書羣

```sh
x feishu bot send --text "x-cmd 新版本發佈成功"
```

發送一個標題為 "Demo of Feishu"，鏈接到 "https://x-cmd.com/mod/feishu" 的消息

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | 發送原始的 JSON 數據 |
| [x feishu bot send --text](#x-feishu-bot-send-text) | 發送文本消息 |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | 發送富文本消息，由文字，圖片，超鏈接組成 |
| [x feishu bot send --image](#x-feishu-bot-send-image) | 發送圖片消息 |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | 分享羣名片 |


### x feishu bot send --raw

發送原始的 JSON 數據


- **Examples**:

發送文本消息到飛書羣

```sh
x feishu send --raw - <<A
  {
      "msgtype": "text",
      "text": {
          "content": "<content>"
      }
  }
  A
```

從文件中讀取 JSON 數據併發送消息

```sh
cat markdown.json | x feishu send --raw -
```

- **Usage**:

```sh
x feishu bot send --raw <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發送的原始 JSON 消息內容，可以使用 "-" 從標準輸入讀取 JSON 數據 |


### x feishu bot send --text

發送文本消息


- **Examples**:

發送文本消息到飛書羣

```sh
x feishu send --text "x-cmd 新版本發佈成功"
```

- **Usage**:

```sh
x feishu bot send --text <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文本消息內容 |


### x feishu bot send --richtext

發送富文本消息，由文字，圖片，超鏈接組成


- **Examples**:

發送一個標題為 "Demo of Feishu"，鏈接到 "https://x-cmd.com/mod/feishu" 的消息

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Usage**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

發送圖片消息


- **Examples**:

發送本地圖片到你的飛書

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **Usage**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

分享羣名片



::: tip
羣 ID 獲取説明：https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **Examples**:

發送羣名片到你的飛書

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **Usage**:

```sh
x feishu bot send --share_chat
```