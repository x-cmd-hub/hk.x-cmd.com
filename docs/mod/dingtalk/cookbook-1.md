---
url: /mod/dingtalk/cookbook-1.md
---

# x dingtalk - 使用釘釘羣機器人發送消息

## 初始化配置，設置 webhook URL

要開始使用釘釘羣機器人發送消息，首先需要獲取 Webhook URL。請按照以下步驟進行操作：

::::ul
:::li 添加機器人
在你的釘釘羣中，點擊右上角的 "..." 按鈕
:::

:::li 選擇智能羣助手
選擇 "智能羣助手" -> "添加機器人"
:::

:::li 創建自定義機器人
選擇 "自定義機器人"，並按照提示完成創建。創建成功後，即可在該機器人詳情頁找到 webhook URL
:::
::::

獲取到 Webhook URL 後，可以使用 `init` 命令，將 webhook URL 粘貼到指定位置，即可快速完成初始化配置。

```sh
x dingtalk init
```

**image demo**

此外，你還可以通過運行以下命令來添加 Webhook URL：

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## 發送簡單文本消息

完成初始化配置後，只需要指定消息類型和內容即可輕鬆地將消息發送到羣聊中。

```sh
x dingtalk send --text "x-cmd 新版本發佈成功"
```

**image demo**

## 發送 markdown 消息

如果你希望以更具格式化的方式發送消息，可以使用 Markdown 格式。

```sh
x dingtalk send --markdown --title "x-cmd 新版本發佈" "## ✅  x-cmd 新版本 v1.0.0 發佈成功 <at>所有人</at>\n已安裝 **x-cmd** 的用户，快使用 `x upgrade` 升級吧！\n>官網: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
注意：釘釘的Markdown語法可能與其他平台略有不同，`@所有人` 需要使用 `<at>所有人</at>` 或類似的語法
:::

**image demo**

## 發送鏈接消息

釘釘也支持發送鏈接消息，方便用户快速訪問相關資源。

```sh
x dingtalk send --link \
  --title "x-cmd 官網" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "歡迎訪問 x-cmd 官網！"
```

**image demo**

## 發送富文本消息 (ActionCard)

釘釘的富文本消息通常以 ActionCard 的形式呈現，可以包含按鈕等交互元素。

```sh
x dingtalk send --sing_action \
  --title "x-cmd 新版本發佈" \
  --text "x-cmd 發佈了新版本，快去升級吧！" \
  --btn "查看詳情" "https://x-cmd.com"
```

::: tip
這裏展示了單按鈕的 ActionCard，也可以使用 `--multi_action` 發送多按鈕的 ActionCard
:::

**image demo**

## 使用不同的羣機器人發送消息

`x dingtalk` 同樣支持使用不同的羣機器人發送消息，方法與 `x qywx` 類似，可以使用 `--webhook` 參數臨時指定 webhook URL，或者通過配置文件管理多個機器人。 (配置文件部分內容與qywx相同，可以參考qywx章節)

通過以上步驟，你就可以輕鬆地使用 `x dingtalk` 向你的釘釘羣發送各種類型的消息了。記得替換示例中的圖片路徑為實際有效的圖片鏈接。
