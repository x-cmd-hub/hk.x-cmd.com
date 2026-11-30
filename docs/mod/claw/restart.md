---
url: /mod/claw/restart.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> restart

重啓 x claw 後台服務，重新連接 IM 平台


::: tip 重啓 x-claw-service 後台服務，並自動恢復所有已激活的 IM 連接。
如果沒有已激活的 IM 聊天，重啓後不會自動連接任何平台。

連接/斷開 IM 請使用 `x claw connect <im>` / `x claw disconnect <im>`。
:::


## Examples

場景: 重啓服務並恢復已激活的 IM 連接

```sh
x claw restart
```

場景: 修改配置後重啓整個網關

```sh
x claw restart
```

## Usage

```sh
x claw restart
```