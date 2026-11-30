---
url: /mod/telegram/cookbook-1.md
---

# x telegram - 使用 Telegram 羣機器人發送消息

## 初始化配置，設置 webhook URL

要開始使用 Telegram 機器人發送消息，首先需要獲取你的 Bot Token 和 Chat ID。請按照以下步驟進行操作：

::::ol
:::li 創建 Telegram Bot
在 Telegram 中搜索 `BotFather` 並按照其指示創建一個新的 Bot。你將獲得一個唯一的 Bot Token
:::

:::li 獲取 Chat ID
可以使用一些在線工具或 Telegram Bot API 來獲取你的目標羣組或頻道的 Chat ID。Chat ID 是一個數字，用於標識你的目標羣組或頻道
:::
::::

獲取到 Bot Token 和 Chat ID 後，可以使用 `init` 命令，或者 `--cfg` 命令來完成初始化配置。`init` 命令將引導你逐步輸入信息。

```sh
x telegram init
```

**image demo**

::: tip
你也可以直接使用 --cfg 命令添加 Bot Token 和 Chat ID
:::

你也可以直接使用 `--cfg` 命令添加 Bot Token 和 Chat ID：

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## 發送簡單文本消息

完成初始化配置後，你可以發送簡單的文本消息：

```sh
x telegram send --text "x-cmd 新版本發佈成功"
```

**image demo**

## 發送圖片消息

發送圖片消息需要指定圖片文件路徑：

```sh
x telegram send --image --file_path ./image.jpg
```

**image demo**

## 發送其他類型的消息

`x telegram` 支持發送多種類型的消息，包括：視頻、音頻、文檔等等。  請參考 `x telegram --help` 獲取完整的命令列表和參數説明。  例如發送視頻：

```sh
x telegram send --video --file_path ./video.mp4
```

## 使用不同的機器人或羣組發送消息

`x telegram` 可以管理多個機器人和羣組的配置。

### 使用 `--token` 和 `--chat_id` 參數

你可以臨時指定不同的 Bot Token 和 Chat ID 來發送消息：

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "A test message"
```

**image demo**

### 使用配置文件 Profile

類似於 `qywx`，你可以創建配置文件來管理多個機器人和羣組。

首先，創建一個名為 `mybot` 的 Profile，並將 Bot Token 和 Chat ID 保存到該 Profile 中：

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

然後，你可以使用 `mybot` Profile 發送消息：

```sh
x telegram :mybot send --text "A test message from mybot"
```

**image demo**

::: warning
記住替換 `<your_bot_token>` 和 `<your_chat_id>` 為你實際的 Bot Token 和 Chat ID
:::
