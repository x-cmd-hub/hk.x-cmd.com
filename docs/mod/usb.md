---
url: /mod/usb.md
---
# x usb

USB 工具：三種模式（x usb、x usb info、x usb ls），跨平台，支持 TTY 彩色輸出


::: tip USB 工具三種模式：
- "x usb"（默認 = sum）：詳細設備信息 + 緊湊設備表格
- "x usb info"：key:value 格式的詳細 USB 設備信息

  （名稱、廠商、序列號、速度、產品 ID、廠商 ID、設備版本、位置）
- "x usb ls"：緊湊設備表格（DEVICE、VENDOR、SPEED、SERIAL）

跨平台（macOS/Linux），支持 TTY 彩色輸出。

速度顯示人類可讀標籤：12M (USB 1.1)、480M (USB 2.0)、

5G (USB 3.0)、10G (USB 3.1/3.2)。
:::


## Examples

示例: 顯示完整 USB 概覽（info + ls 表格）

```sh
x usb
```

示例: 僅顯示 USB 設備詳細信息

```sh
x usb info
```

示例: 緊湊表格列出 USB 設備

```sh
x usb ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x usb sum](/mod/usb/sum.md) | 顯示完整 USB 概覽（等同於 x usb）。 |
| [x usb info](/mod/usb/info.md) | 以 key:value 格式顯示詳細 USB 設備信息。 |
| [x usb ls](/mod/usb/ls.md) | 顯示緊湊 USB 設備表格。 |
