---
url: /mod/cron/add.md
---
# x cron add

添加一個 cron 任務


::: tip
不確定 cron 表達式寫得對不對？先用 x cron match 測試一下
:::


## Usage

```sh
x cron add [OPTIONS] [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | cron 時間表達式（分鐘 小時 日 月 星期） |
| `#2` | 要執行的命令 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間（默認 DEFAULT） |
| `--name` |  | 指定任務名稱（必須唯一） |
| `--desc` |  | 任務描述 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | 只執行一次，執行後自動刪除 |
