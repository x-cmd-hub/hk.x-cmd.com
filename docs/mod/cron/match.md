---
url: /mod/cron/match.md
---
# x cron match

測試指定時間是否匹配 cron 表達式（默認使用當前時間）


::: tip
寫好 cron 表達式後先 match 一下驗證，再 add 到任務列表
:::


## Usage

```sh
x cron match <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | cron 時間表達式 |
| `#2` | 測試時間（格式：分 時 日 月 星期），省略則使用當前時間 |
