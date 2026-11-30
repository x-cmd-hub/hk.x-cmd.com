---
url: /mod/qywx/cookbook-1.md
---

# x qywx - 使用羣機器人發送消息

## 初始化配置，設置 webhook URL

要開始使用羣機器人發送消息，首先需要獲取 Webhook URL。請按照以下步驟進行操作：

::::ul
:::li 添加機器人
在你的企業微信羣中，點擊右上角的 "..." 按鈕
:::

:::li 選擇添加羣機器人
選擇 "添加羣機器人"
:::

:::li 獲取 Webhook URL
創建成功後，即可在該機器人詳情頁找到 webhook URL
:::
::::

獲取到 Webhook URL 後，使用 `init` 命令，將 webhook URL 粘貼到指定位置，即可快速完成初始化配置。

```sh
x qywx init
```

![x qywx init](/image/mod/qywx.init.webp)

::: tip
你還可以通過運行以下命令來添加 Webhook URL
:::

此外，你還可以通過運行以下命令來添加 Webhook URL：

```sh
x qywx --cfg webhook=<webhook_URL>
```

## 發送簡單文本消息

完成初始化配置後，只需要指定消息類型和內容即可輕鬆地將消息發送到羣聊中。

```sh
x qywx send --text "x-cmd 新版本發佈成功"
```

![x qywx send --text](/image/mod/qywx.1_1.webp)
![text](/image/mod/qywx.1_2.webp)

## 發送 markdown 消息

如果你希望以更具格式化的方式發送消息，可以使用 Markdown 格式。

```sh
x qywx send --markdown '## ✅  x-cmd 新版本 v1.0.0 發佈成功 <@all>
已安裝 **x-cmd** 的用户，快使用 `x upgrade` 升級吧！
>官網: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/image/mod/qywx.2_1.webp)
![markdown](/image/mod/qywx.2_2.webp)

## 發送富文本消息

如果你想發送包含圖片和鏈接的富文本消息，可以使用以下命令：

```sh
x qywx send --richtext \
   --title "Demo of qywx"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "Welcome to x-cmd's website for details."
```

![x qywx send --richtext](/image/mod/qywx.3_1.webp)
![richtext](/image/mod/qywx.3_2.webp)

## 使用不同的羣機器人發送消息

`x qywx` 可以根據需要選擇不同的羣機器人發送消息。

### 使用 `--webhook` 參數

如果你想臨時使用其他羣機器人的 Webhook URL，可以使用 `--webhook` 參數。

```sh
x qywx send --text --webhook <webhook> "A test"
```

![x qywx send --webhook](/image/mod/qywx.4_1.webp)

### 使用配置文件 Profile

此外，你還可以通過配置文件來管理不同的羣機器人。
首先，創建一個名為 xbot 的 Profile，並將指定的 `<webhook>` 保存到該 Profile 中:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

然後，你可以使用 `xbot` Profile 中配置的 Webhook URL 發送消息：

```sh
# `:` 前綴用於指定要使用的 Profile
x qywx :xbot send --text "A test"
```

![x qywx :xbot](/image/mod/qywx.5_1.webp)
![xbot](/image/mod/qywx.5_2.webp)

通過這種方式，你可以快速切換到其他機器人，而無需修改全局配置。
