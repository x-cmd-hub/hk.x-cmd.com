---
url: /mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

啓動 x claw 後台服務


::: tip 僅啓動 x-claw-service 後台服務，不會自動連接任何 IM 平台。
啓動後可通過 `x claw connect <im>` 連接指定平台，例如：

  x claw connect weixin

  x claw connect telegram

  x claw connect qywx

  x claw connect feishu:groups

  x claw connect feishu:oc_xxx

如果啓動時檢測到有已激活的 IM 聊天，服務心跳會自動保持其連接；

如果沒有，會提示一個推薦的可連接平台。
:::


## Examples

場景: 啓動 claw 後台服務

```sh
x claw start
```

場景: 啓動後手動連接微信

```sh
x claw connect weixin
```

場景: 啓動後手動連接飛書所有羣聊

```sh
x claw connect feishu:groups
```

## Usage

```sh
x claw start
```