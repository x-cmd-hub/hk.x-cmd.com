---
url: /mod/date/parse.md
---
# x date parse

將格式化時間字符串解析為 epoch 時間戳（默認 fmt='%Y-%m-%dT%H:%M:%S%z'，未指定時區則用系統 TZ）

## Usage

```sh
x date parse <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 時間字符串（必填） |
| `#2` | 自定義 fmt 格式，可選；支持 %Y %y %m %d %H %M %S %z %:z %% |
