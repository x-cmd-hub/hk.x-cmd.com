---
url: /mod/date/dump.md
---
# x date dump

格式化輸出當前時間或時間戳；省略 --&lt;fmt&gt; 時默認為 ISO 格式

## Examples

示例: 以 ISO 格式輸出當前時間（dump 默認）

```sh
x date dump
```

示例: 顯式指定 ISO 格式輸出當前時間

```sh
x date dump --iso
```

示例: UTC 零時區 ISO 格式

```sh
x date dump --iso0
```

示例: 字符串格式，適合文件名

```sh
x date dump --str
```

示例: 變量名格式

```sh
x date dump --varname
```

示例: UTC 變量名格式（無時區偏移）

```sh
x date dump --varname0
```

示例: UTC 短格式 ID

```sh
x date dump --vlid
```

示例: RFC 3339 格式輸出

```sh
x date dump --rfc
```

示例: Email 頭格式 (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

示例: 用 strftime 風格自定義格式輸出

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

示例: 用 Go 風格時間格式輸出

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

示例: 時間戳轉 ISO 格式（支持秒/毫秒/小數）

```sh
x date dump --iso 1743038674
```

示例: 時間戳轉字符串格式

```sh
x date dump --str 1743038674
```

示例: 時間戳轉變量名格式

```sh
x date dump --varname 1743038674
```

示例: 時間戳轉 UTC 短格式 ID

```sh
x date dump --vlid 1743038674
```

示例: 指定時區偏移輸出

```sh
x date dump --offset '+0000' --iso
```

示例: 當前時間加 1 天后再格式輸出

```sh
x date dump -v 1d --iso
```

示例: 反向輸出原始 epoch 秒數

```sh
x date dump --second 1743038674
```

## Usage

```sh
x date dump [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 可選時間戳（秒級/毫秒級/帶小數），省略時使用當前時間 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--iso` | ISO 格式 YYYY-MM-DDThh:mm:ss+tz |
| `--str` | 字符串格式 YYYY-MM-DD_hh:mm:ss+tz（適合文件名） |
| `--varname` | 變量名格式 YYYY_MM_DD_hh_mm_ss_tz |
| `--vlid` | UTC 短格式 ID YYMMDD_hhmmss（variable length ID） |
| `--rfc` | RFC 3339 格式 YYYY-MM-DD hh:mm:ss+tz（ISO 8601 兼容，空格分隔） |
| `--email` | Email 頭格式 (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | 自定義 strftime 格式字符串，支持 %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% |
| `--go` | Go 風格時間格式（參考時間 2006-01-02 15:04:05 MST），自動轉換為 --fmt |
| `--offset` | 顯式指定時區偏移（如 +0800 / -0500 / +0000），省略時使用系統時區 |
| `--second` | 反向輸出原始 epoch 秒數（其它 --&lt;fmt&gt; 輸出日期字符串） |
| `-v` | 應用時間偏移（humantime 單位：1d/2h/30m/1y1mo 或裸秒數），再格式輸出 |
