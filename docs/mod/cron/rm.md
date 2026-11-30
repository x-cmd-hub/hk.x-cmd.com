---
url: /mod/cron/rm.md
---
# x cron rm

刪除指定任務


::: tip
刪除前想確認任務內容？用 x cron ls 先查看
:::


## Usage

```sh
x cron rm [OPTIONS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 任務名稱（兼容用法，推薦用 --name） |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間（默認 DEFAULT） |
| `--name` |  | 任務名稱 |
