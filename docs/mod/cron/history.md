---
url: /mod/cron/history.md
---
# x cron history

查看任務的執行詳情（省略時間戳時顯示最近一次）

## Usage

```sh
x cron history [OPTIONS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 任務名稱 |
| `#2` | 執行時間戳（unix epoch），省略則顯示最近一次 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間（默認 DEFAULT） |
