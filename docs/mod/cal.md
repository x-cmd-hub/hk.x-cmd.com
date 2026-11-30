---
url: /mod/cal.md
---
# x cal

cal 模組是在經典日曆命令基礎上的增強版本，支持星座、週數等擴展信息，

提供多種日曆視圖。

## Examples

示例: 顯示當前月日曆

```sh
x cal
```

示例: 顯示指定月份日曆

```sh
x cal 12 2024
```

示例: 顯示全年日曆

```sh
x cal 2024
```

示例: 查詢指定日期星座

```sh
x cal zodiac 2025-06-22
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cal zodiac](/mod/cal/zodiac.md) | 根據日期查詢星座。支持 MM-DD 或 MM/DD 格式，如 6-22、06/22。

根據語言環境自動輸出中文星座名（如"獅子座"）或英文星座名（如"Leo"）。 |
