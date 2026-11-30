---
url: /mod/feishu/cookbook-1.md
---

# x feishu - 使用飛書羣機器人發送消息

## 初始化配置，設置 webhook URL

要開始使用飛書羣機器人發送消息，首先需要獲取 Webhook URL。請按照以下步驟進行操作：

::::ol
:::li 添加機器人
在你的飛書羣中，點擊右上角的 "..." 按鈕
:::

:::li 選擇添加機器人
選擇 "添加機器人"
:::

:::li 選擇自定義機器人
選擇 "自定義機器人"
:::

:::li 創建並獲取 URL
創建成功後，即可在該機器人詳情頁找到 webhook URL (注意選擇 `v3` 版本的機器人)
:::
::::

獲取到 Webhook URL 後，可以使用 `init` 命令，將 webhook URL 粘貼到指定位置，即可快速完成初始化配置。

```sh
x feishu init
```

**image demo**

此外，你還可以通過運行以下命令來添加 Webhook URL：

```sh
x feishu --cfg webhook=<webhook_URL>
```

## 發送簡單文本消息

完成初始化配置後，只需要指定消息類型和內容即可輕鬆地將消息發送到羣聊中。

```sh
x feishu send --text "x-cmd 新版本發佈成功"
```

**image demo**

## 發送富文本消息

飛書機器人支持發送富文本消息，包含文本、圖片、鏈接等。

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**image demo**

## 發送圖片消息

你可以通過 `image_key` 發送圖片消息，`image_key` 需要通過飛書的圖片上傳接口獲取。

```sh
x feishu send --image --image_key <image_key>
```

**image demo**

## 發送分享羣名片消息

你可以分享羣名片到飛書羣。

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**image demo**

## 使用不同的羣機器人發送消息

`x feishu` 可以根據需要選擇不同的羣機器人發送消息。

### 使用 `--webhook` 參數

如果你想臨時使用其他羣機器人的 Webhook URL，可以使用 `--webhook` 參數。

```sh
x feishu send --text --webhook <webhook> "A test"
```

**image demo**

### 使用配置文件 Profile

此外，你還可以通過配置文件來管理不同的羣機器人。
首先，創建一個名為 `xbot` 的 Profile，並將指定的 `<webhook>` 保存到該 Profile 中:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

然後，你可以使用 `xbot` Profile 中配置的 Webhook URL 發送消息：

```sh
# `:` 前綴用於指定要使用的 Profile
x feishu :xbot send --text "A test"
```

**image demo**

通過這種方式，你可以快速切換到其他機器人，而無需修改全局配置。

::: warning
請記得替換所有 `/image/mod/feishu.*.webp` 為實際的圖片路徑和文件名
:::
