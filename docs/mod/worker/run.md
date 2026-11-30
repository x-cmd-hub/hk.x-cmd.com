---
url: /mod/worker/run.md
---
# x worker run

啓動一個後台 Worker 進程


::: tip
寫了一個長跑腳本不想佔終端？用 --name 命名後啓動，日誌自動保存在 runner.$name 目錄
:::


## Usage

```sh
x worker run [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間 |
| `--name` |  | 指定 Worker 名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--` | 分隔選項與要執行的命令 |
