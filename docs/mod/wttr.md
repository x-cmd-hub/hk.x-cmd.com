---
url: /mod/wttr.md
---
# x wttr

wttr 是一個天氣預報模組，通過 wttr.in 獲取任意地點的實時天氣信息及 3 天預報。支持城市、機場（IATA 代碼）、GPS 座標和區域代碼查詢。還可以查看月相和自定義温度/風速單位。

## Examples

示例: 查看當前位置的天氣

```sh
x wttr
```

示例: 查看中山市的天氣

```sh
x wttr zhongshan
```

示例: 查看北京的天氣

```sh
x wttr Beijing
```

示例: 查看當前月相

```sh
x wttr moon
```

示例: 查看指定日期的月相

```sh
x wttr moon@2024-01-01
```

示例: 使用交互式 app 查看天氣

```sh
x wttr --app
```

示例: 查看當天天氣 (簡潔格式)

```sh
x wttr --api "?1n"
```

示例: 使用公制單位顯示天氣

```sh
x wttr --unit m
```

示例: 使用英制單位顯示天氣

```sh
x wttr --unit u
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wttr :help](/mod/wttr/:help.md) | 查看 wttr.in 官方 help 文檔 |
| [x wttr --app](/mod/wttr/--app.md) | 顯示當前位置的天氣預報 |
| [x wttr --api](/mod/wttr/--api.md) | 提供指定的參數 |
| [x wttr --unit](/mod/wttr/--unit.md) | 全局設置温度以及風速所用的單位; 默認使用 adapt（自動感應） 參數 |
