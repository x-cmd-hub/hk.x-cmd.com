---
url: /mod/hw.md
---
# x hw

外設硬件工具三種模式：x hw（默認=sum）、x hw info、x hw ls、x hw --fresh。跨平台（macOS/Linux），支持 TTY 彩色輸出。

## Examples

示例: 顯示完整外設概覽（外設表格 + 網絡接口）

```sh
x hw
```

示例: 顯示詳細外設信息

```sh
x hw info
```

示例: 緊湊表格列出所有外設

```sh
x hw ls
```

示例: 強制刷新緩存並顯示概覽

```sh
x hw --fresh
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hw sum](/mod/hw/sum.md) | 默認子命令（等同於直接運行 x hw）。顯示外設概覽表格，然後顯示網絡接口表格。 |
| [x hw info](/mod/hw/info.md) | 以 key:value 格式顯示詳細外設信息。段落：藍牙、音頻、攝像頭、讀卡器、電池、Thunderbolt、HID。 |
| [x hw ls](/mod/hw/ls.md) | 顯示緊湊設備表格，列：TYPE、DEVICE、DETAIL。 |
