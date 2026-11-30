---
url: /mod/cron/ls.md
---
# x cron ls

列出當前命名空間下的所有任務（TSV 格式：名稱 表達式 描述 一次性 上次開始 上次結束 上次狀態 上次退出碼 命令）


::: tip
TSV 輸出，適合管道處理；結合 x cron ls &#124; grep 快速篩選任務
:::


## Usage

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間（默認 DEFAULT） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tsv` | 以 TSV 格式輸出 |
| `--auto` | 自動判斷輸出格式 |
