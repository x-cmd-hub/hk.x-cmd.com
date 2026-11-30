---
url: /mod/discord/cookbook-1.md
---

# x discord - 使用 Discord 羣機器人發送消息

## 初始化配置，設置 webhook URL

要開始使用 Discord 羣機器人發送消息，首先需要獲取 Webhook URL。請按照以下步驟進行操作：

::::ol
:::li 進入頻道設置
在你的 Discord 服務器中，找到你想要發送消息的頻道
:::

:::li 打開設置
點擊頻道右上角的齒輪圖標（設置）
:::

:::li 創建 Webhook
在左側菜單中選擇"Webhook" -> 點擊"創建Webhook"
:::

:::li 配置並保存
為你的Webhook設置名稱和頭像（可選），然後點擊"創建"。你將看到生成的 Webhook URL
:::
::::

獲取到 Webhook URL 後，可以使用 `init` 命令，將 webhook URL 粘貼到指定位置，即可快速完成初始化配置。

```sh
x discord init
```

**discord image demo**

::: tip
你也可以通過運行以下命令來添加 Webhook URL
:::

你也可以通過運行以下命令來添加 Webhook URL：

```sh
x discord --cfg webhook=<webhook_URL>
```

## 發送簡單文本消息

完成初始化配置後，只需要指定消息內容即可輕鬆地將消息發送到 Discord 頻道中。

```sh
x discord send --text "x-cmd 新版本發佈成功!"
```

**discord image demo**

## 發送嵌入式消息 (Card)

Discord 支持更豐富的消息類型，例如嵌入式消息 (Card)，可以包含標題、描述、圖片、字段等信息。

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "新版本發佈!" \
  --description "x-cmd 新版本 v1.0.0 發佈成功！" \
  --url "https://x-cmd.com" \
  --color 16711680  # 紅色
```

**discord image demo**

## 發送文件

你可以使用 `--file` 參數發送本地文件到 Discord 頻道。

```sh
x discord send --file --file_path ./my_image.png
```

**discord image demo**

## 使用不同的羣機器人發送消息

`x discord` 可以根據需要選擇不同的羣機器人發送消息。

### 使用 `--webhook` 參數

如果你想臨時使用其他羣機器人的 Webhook URL，可以使用 `--webhook` 參數。

```sh
x discord send --text --webhook <webhook> "A test"
```

**discord image demo**

### 使用配置文件 Profile

::: tip
通過配置文件來管理不同的 Discord 機器人
:::

你還可以通過配置文件來管理不同的 Discord 機器人。
首先，創建一個名為 `mybot` 的 Profile，並將指定的 `<webhook>` 保存到該 Profile 中:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

然後，你可以使用 `mybot` Profile 中配置的 Webhook URL 發送消息：

```sh
# `:` 前綴用於指定要使用的 Profile
x discord :mybot send --text "A test"
```

**discord image demo**

通過這種方式，你可以快速切換到其他機器人，而無需修改全局配置。
