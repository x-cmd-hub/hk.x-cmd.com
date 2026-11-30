---
url: /mod/date/minus.md
---
# x date minus

計算兩個時間之差（輸出秒數、人類可讀時長、或天數）；支持 epoch 秒數或日期字符串；單參數則與當前時間作差

## Usage

```sh
x date minus <#1> <#2> <#3>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 第一個時間（epoch 秒數或日期字符串） |
| `#2` | 第二個時間（可選，默認當前時間） |
| `#3` | 修飾符：--human 輸出 1d2h3m4s，--day 按天取整（向正方向舍入） |
