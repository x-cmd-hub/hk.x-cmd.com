---
url: /mod/date.md
---
# x date

獲取當前時間、按格式轉換時間戳、計算時間差


::: tip 默認以 ISO 格式輸出當前時間（等價於 x date dump）
省略 --&lt;fmt&gt; 時使用 ISO 格式；省略 &lt;timestamp&gt; 時使用當前時間

支持秒級/毫秒級/小數時間戳（1743038674 / 1743038674123 / 1743038674.123）
:::

::: tip
對於開發者，可以使用 timestamp_ 進行加速
:::


## Examples

示例: 以 ISO 格式輸出當前時間（默認 dump 行為）

```sh
x date dump
```

示例: 字符串格式，適合文件名

```sh
x date dump --str
```

示例: UTC 短格式 ID

```sh
x date dump --vlid
```

示例: 時間戳轉 ISO 格式（支持秒/毫秒/小數）

```sh
x date dump --iso 1743038674
```

示例: 用 strftime 風格自定義格式輸出

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

示例: 獲取當前時間戳（秒）

```sh
x date timestamp
```

示例: ISO 時間字符串轉時間戳

```sh
x date timestamp '2026-03-27 12:00:00'
```

示例: 日期字符串轉時間戳

```sh
x date iso2ts '2026-03-27'
```

示例: vlid 短格式 ID 轉時間戳

```sh
x date vlid2ts '260327_092434'
```

示例: 計算兩個日期相差天數

```sh
x date diff '2026-01-01' '2026-03-27'
```

示例: 計算指定日期到今天的距離

```sh
x date diff '2026-03-27'
```

示例: 計算兩個 epoch 時間之差（秒）

```sh
x date minus 1743038674 1743000000
```

示例: 用人類可讀格式顯示時間差

```sh
x date minus --human 1743038674 1743000000
```

示例: 按天計算時間差

```sh
x date minus --day 1743038674 1743000000
```

示例: 兩個日期字符串相減

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

示例: 將 ISO 時間字符串解析為時間戳

```sh
x date parse '2026-03-27T09:24:34+0800'
```

示例: 用自定義 fmt 解析時間字符串

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x date dump](/mod/date/dump.md) | 格式化輸出當前時間或時間戳；省略 --&lt;fmt&gt; 時默認為 ISO 格式 |
| [x date timestamp](/mod/date/timestamp.md) | 獲取當前時間戳（秒級），或將時間字符串轉換為時間戳（支持多種 ISO 格式） |
| [x date timestamp_](/mod/date/timestamp_.md) | 獲取當前時間戳保存到變量 x_，或轉換時間字符串為時間戳（非輸出形式） |
| [x date iso2ts](/mod/date/iso2ts.md) | 將 ISO 格式時間字符串轉換為時間戳（秒級） |
| [x date vlid2ts](/mod/date/vlid2ts.md) | 將 vlid 格式（YYMMDD_hhmmss）轉換為時間戳（秒級） |
| [x date parse](/mod/date/parse.md) | 將格式化時間字符串解析為 epoch 時間戳（默認 fmt='%Y-%m-%dT%H:%M:%S%z'，未指定時區則用系統 TZ） |
| [x date diff](/mod/date/diff.md) | 計算兩個日期之間的天數差（單參數則計算到今天的距離） |
| [x date minus](/mod/date/minus.md) | 計算兩個時間之差（輸出秒數、人類可讀時長、或天數）；支持 epoch 秒數或日期字符串；單參數則與當前時間作差 |
