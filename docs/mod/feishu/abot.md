---
url: /mod/feishu/abot.md
---
# x feishu abot

使用飛書智能機器人發送消息和管理監聽服務

## Examples

使用智能機器人發送文本消息

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

使用智能機器人回覆指定消息

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

給指定消息添加表情回覆

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

刪除指定消息的表情回覆

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

啓動智能機器人監聽服務

```sh
x feishu abot service start
```

查看指定會話的數據文件路徑

```sh
x feishu abot data which <chat_id>
```

獲取當前應用的基礎信息

```sh
x feishu abot info
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | 獲取飛書應用的基礎信息 |
| [x feishu abot send](#x-feishu-abot-send) | 使用飛書智能機器人發送消息 |
| [x feishu abot reply](#x-feishu-abot-reply) | 使用飛書智能機器人回覆指定消息 |
| [x feishu abot reaction](#x-feishu-abot-reaction) | 管理消息的表情回覆（reaction） |
| [x feishu abot service](#x-feishu-abot-service) | 管理智能機器人監聽服務 |
| [x feishu abot data](#x-feishu-abot-data) | 管理智能機器人數據文件 |


### x feishu abot info

獲取飛書應用的基礎信息



::: tip app_id 是飛書應用的唯一標識（形如 cli_xxxxx），在飛書開放平台創建應用時獲得
省略 --appid 時使用 me，等同於查詢當前已配置的應用

查詢其他應用的信息需額外申請「獲取應用信息」權限（admin:app.info:readonly）
:::

::: tip open_id（默認）— 標識用户在當前應用中的身份，同一用户在不同應用中 open_id 不同
--id_type 用於指定返回信息中用户字段（creator_id、owner_id 等）的 ID 類型


union_id — 標識用户在應用開發商下的身份，可跨同一開發商的多個應用關聯同一用户

user_id — 標識用户在租户內的身份，同一租户內所有應用共享，需額外申請 contact:user.employee_id:readonly 權限

一般情況下保持默認 open_id 即可；需要跨應用或跨租户打通用户數據時才需要切換
:::


- **Examples**:

獲取當前應用的信息（等同於 --appid me）

```sh
x feishu abot info
```

獲取指定應用的信息

```sh
x feishu abot info --appid <app_id>
```

- **Usage**:

```sh
x feishu abot info [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | 應用的 app id（省略則使用 me 查詢當前應用） |
| `--lang` &lt;lang&gt; |  | 指定獲取應用在該語言下的信息（zh_cn / en_us / ja_jp，默認 zh_cn） |
| `--id_type` &lt;id_type&gt; |  | 用户 ID 類型（open_id / union_id / user_id，默認 open_id） |


### x feishu abot send

使用飛書智能機器人發送消息


- **Examples**:

發送文本消息到指定會話

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

發送圖片消息到指定會話

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

發送文件到指定會話

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

發送 Markdown 卡片消息（支持代碼塊、表格等完整渲染）

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | 發送文本消息到指定會話 |
| [x feishu abot send --image](#x-feishu-abot-send-image) | 發送圖片消息到指定會話 |
| [x feishu abot send --file](#x-feishu-abot-send-file) | 發送文件到指定會話 |
| [x feishu abot send --card](#x-feishu-abot-send-card) | 發送 Markdown 卡片消息（基於飛書 Schema 2.0 interactive 卡片，支持代碼塊、表格等完整 Markdown 渲染） |


### x feishu abot send --text

發送文本消息到指定會話


- **Examples**:

發送文本消息到指定會話

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

指定 --messageid 時改為回覆該消息

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

發送文本消息並保存到數據文件

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **Usage**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 會話 ID |
| `--messageid` &lt;message_id&gt; |  | 目標消息 ID；指定後將以回覆該消息的形式發送（走回復接口，此時可省略 --chatid） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | 將發送的消息內容記錄到數據文件 |


### x feishu abot send --image

發送圖片消息到指定會話


- **Examples**:

發送圖片消息到指定會話

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

發送圖片並保存到數據文件

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **Usage**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 會話 ID |
| `--messageid` &lt;message_id&gt; |  | 目標消息 ID；指定後將以回覆該消息的形式發送（走回復接口，此時可省略 --chatid） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | 保存圖片副本，並記錄圖片路徑到數據文件 |


### x feishu abot send --file

發送文件到指定會話


- **Examples**:

發送文件到指定會話

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

發送文件並保存到數據文件

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **Usage**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 會話 ID |
| `--messageid` &lt;message_id&gt; |  | 目標消息 ID；指定後將以回覆該消息的形式發送（走回復接口，此時可省略 --chatid） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | 保存文件副本，並記錄路徑到數據文件 |


### x feishu abot send --card

發送 Markdown 卡片消息（基於飛書 Schema 2.0 interactive 卡片，支持代碼塊、表格等完整 Markdown 渲染）


- **Examples**:

把 Markdown 文件作為卡片發送（最常用）

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

單行 Markdown 直接傳字符串（支持加粗、鏈接、emoji）

```sh
x feishu abot send --card --chatid <chat_id> '**任務完成** ✅ 詳見 [構建報告](https://github.com/x-cmd/x-cmd)'
```

通過管道從 stdin 讀取命令輸出作為卡片正文

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **Usage**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 會話 ID |
| `--messageid` &lt;message_id&gt; |  | 目標消息 ID；指定後將以回覆該消息的形式發送（走回復接口，此時可省略 --chatid） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | 從指定文件讀取 Markdown 內容 |
| `--fp` | 將發送的卡片內容記錄到數據文件 |
| `-j`, `--json` | 輸出飛書 API 原始 JSON 響應 |


### x feishu abot reply

使用飛書智能機器人回覆指定消息


- **Examples**:

回覆指定消息

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

以話題形式回覆指定消息

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **Usage**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 回覆的文本內容（支持 Markdown） |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 待回覆的消息 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--thread` | 以話題形式回覆 |
| `-j`, `--json` | 輸出飛書 API 原始 JSON 響應 |


### x feishu abot reaction

管理消息的表情回覆（reaction）



::: tip emoji_type 的取值參見飛書表情文案説明：
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

常用值：SMILE、THUMBSUP、DONE、OK、HEART 等

add 成功後會返回 reaction_id，rm 時需要用到；只能刪除由自己添加的表情回覆
:::


- **Examples**:

給指定消息添加一個「點贊」表情回覆

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

刪除指定消息的某一表情回覆

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | 給指定消息添加表情回覆 |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | 刪除指定消息的某一表情回覆 |


### x feishu abot reaction add

給指定消息添加表情回覆


- **Examples**:

給指定消息添加一個「點贊」表情回覆

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

給指定消息添加一個「微笑」表情回覆

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **Usage**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | emoji 類型（如 SMILE、THUMBSUP、DONE） |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 目標消息 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | 輸出飛書 API 原始 JSON 響應 |


### x feishu abot reaction rm

刪除指定消息的某一表情回覆


- **Examples**:

刪除指定消息的某一表情回覆

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Usage**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 待刪除的表情回覆 ID（由 reaction add 返回） |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 目標消息 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | 輸出飛書 API 原始 JSON 響應 |


### x feishu abot service

管理智能機器人監聽服務



::: tip 監聽模式有兩種：
1. --admin — 單聊模式（默認），監聽機器人創建者與機器人的單聊，作為私人 AI 助手

   首次啓動需要配置 owner chat_id，服務名：x-feishu-admin-listener

   配置命令：x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — 羣聊模式

   不指定 chat_id：自動獲取所有羣列表並監聽每個羣，服務名：x-feishu-group-listener

   指定 chat_id：監聽指定羣，服務名：x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
chat_id 獲取方式：聊天頁面 -&gt; 右上角設置 -&gt; 底部獲取
:::


- **Examples**:

啓動監聽服務（單聊模式）

```sh
x feishu abot service start
```

以單聊模式啓動

```sh
x feishu abot service start --admin
```

以羣聊模式啓動，監聽所有羣

```sh
x feishu abot service start --group
```

以羣聊模式啓動，監聽指定羣的消息

```sh
x feishu abot service start --group <chat_id>
```

停止監聽服務（單聊模式）

```sh
x feishu abot service stop
```

停止羣聊模式監聽服務

```sh
x feishu abot service stop --group
```

查看監聽服務狀態（單聊模式）

```sh
x feishu abot service status
```

查看羣聊模式服務狀態

```sh
x feishu abot service status --group
```

重啓監聽服務（單聊模式）

```sh
x feishu abot service restart
```

查看指定會話的服務日誌

```sh
x feishu abot service log <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | 啓動智能機器人監聽服務 |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | 停止智能機器人監聽服務 |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | 重啓智能機器人監聽服務 |
| [x feishu abot service status](#x-feishu-abot-service-status) | 查看智能機器人監聽服務狀態 |
| [x feishu abot service log](#x-feishu-abot-service-log) | 查看智能機器人監聽服務日誌 |


### x feishu abot service start

啓動智能機器人監聽服務


- **Examples**:

啓動智能機器人監聽服務（單聊模式）

```sh
x feishu abot service start
```

以單聊模式啓動

```sh
x feishu abot service start --admin
```

以羣聊模式啓動，監聽所有羣

```sh
x feishu abot service start --group
```

以羣聊模式啓動，監聽指定羣的消息

```sh
x feishu abot service start --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | 以羣聊模式啓動，不提供 chat_id 則監聽所有羣 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | 以單聊模式啓動 |


### x feishu abot service stop

停止智能機器人監聽服務


- **Examples**:

停止監聽服務（單聊模式）

```sh
x feishu abot service stop
```

停止單聊模式監聽服務

```sh
x feishu abot service stop --admin
```

停止羣聊模式監聽服務

```sh
x feishu abot service stop --group
```

停止指定羣的監聽服務

```sh
x feishu abot service stop --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | 停止羣聊模式監聽服務 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | 停止單聊模式監聽服務 |


### x feishu abot service restart

重啓智能機器人監聽服務


- **Examples**:

重啓監聽服務（單聊模式）

```sh
x feishu abot service restart
```

以單聊模式重啓

```sh
x feishu abot service restart --admin
```

以羣聊模式重啓

```sh
x feishu abot service restart --group
```

以羣聊模式重啓，指定羣

```sh
x feishu abot service restart --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | 以羣聊模式重啓 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | 以單聊模式重啓 |


### x feishu abot service status

查看智能機器人監聽服務狀態


- **Examples**:

查看監聽服務狀態（單聊模式）

```sh
x feishu abot service status
```

查看單聊模式服務狀態

```sh
x feishu abot service status --admin
```

查看羣聊模式服務狀態

```sh
x feishu abot service status --group
```

查看指定羣的監聽服務狀態

```sh
x feishu abot service status --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | 查看羣聊模式服務狀態 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | 查看單聊模式服務狀態 |


### x feishu abot service log

查看智能機器人監聽服務日誌


- **Usage**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 會話 ID，使用 `x feishu group ls` 獲取 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-n` | 顯示最後 n 行 |
| `-f` | 實時跟蹤日誌 |


### x feishu abot data

管理智能機器人數據文件


- **Examples**:

查看指定會話的數據文件路徑

```sh
x feishu abot data which <chat_id>
```

輸出已發送的消息記錄

```sh
x feishu abot data get <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | 輸出已發送的消息記錄 |


### x feishu abot data get

輸出已發送的消息記錄


- **Examples**:

輸出該會話已發送的消息記錄

```sh
x feishu abot data get <chat_id>
```

- **Usage**:

```sh
x feishu abot data get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 會話 ID |
