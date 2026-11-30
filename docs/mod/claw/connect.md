---
url: /mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

連接指定 IM 平台及會話，激活消息監聽通道。支持同時連接多個平台。


::: tip
連接前會自動確保對應 IM 的後台服務已啓動（如飛書機器人服務、微信消息訂閲等）。連接後會自動啓動對應的 IM 後台服務，斷開會自動停止。
:::

::: tip
連接飛書羣時，chatid 格式為 oc_ 開頭的羣 ID。可通過 `x feishu group ls` 查看可用羣列表及其 ID。連接前需先確保飛書應用已配置完成（x feishu init）。
:::

::: tip
查看當前活躍連接：`x claw connect --ls`
:::


## Examples

場景: 服務已啓動後，一次性連接微信、Telegram 和飛書所有羣聊

```sh
x claw connect weixin telegram feishu:groups
```

場景: 單獨連接飛書指定羣聊（用於按需接入特定討論組）

```sh
x claw connect feishu:oc_xxx
```

場景: 單獨連接微信，適合僅啓用單一平台的場景

```sh
x claw connect weixin
```

場景: 查看當前有哪些 IM 連接處於活躍狀態

```sh
x claw connect --ls
```

## Usage

```sh
x claw connect [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | IM 平台標識，可指定多個。格式為 `im` 或 `im:chatid`。
weixin、telegram、qywx 直接寫名稱即可；feishu 需要指定 chatid，如 `feishu:groups` 或 `feishu:oc_xxx`。
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ls` | 列出當前已激活的連接 |
