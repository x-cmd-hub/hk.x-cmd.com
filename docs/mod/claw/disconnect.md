---
url: /mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

斷開指定 IM 平台及會話的連接，停止對應的消息監聽。支持同時斷開多個平台。

## Examples

場景: 臨時斷開微信、Telegram 和飛書羣聊，保留服務本身運行

```sh
x claw disconnect weixin telegram feishu:groups
```

場景: 僅斷開飛書指定羣聊，不影響其他羣或平台

```sh
x claw disconnect feishu:oc_xxx
```

場景: 完全斷開微信的所有連接

```sh
x claw disconnect weixin
```

## Usage

```sh
x claw disconnect <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | IM 平台標識，可指定多個。格式與 connect 一致：`im` 或 `im:chatid`。
省略 chatid 時斷開該平台的所有連接。
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
