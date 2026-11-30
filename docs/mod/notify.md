---
url: /mod/notify.md
---
# x notify

跨平台發送桌面通知，自動識別系統並使用對應原生通知後端（macOS、Linux、Windows / WSL）


::: tip
後端依賴：macOS 使用 osascript，Linux 使用 notify-send（需 libnotify），Windows / WSL 使用 PowerShell。
:::

::: tip
msg 與 title 中的引號和反斜槓會自動轉義以適配各平台通知接口。
:::

::: tip
macOS 的 `display notification` 不支持自定義 icon，--icon 在 macOS 上會被忽略。
:::


## Examples

示例: 發送一條默認標題的通知

```sh
x notify "build finished"
```

示例: 自定義通知標題

```sh
x notify --title "Build" "build finished"
```

示例: Linux/Windows 上使用自定義圖標

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## Usage

```sh
x notify <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 通知內容 |
