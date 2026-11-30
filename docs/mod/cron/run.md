---
url: /mod/cron/run.md
---
# x cron run

前台運行 cron 守護進程（循環執行，每分鐘檢查並運行匹配任務）


::: tip
調試用，前台運行可看實時輸出；生產環境用 x cron service start 後台啓動
:::


## Usage

```sh
x cron run [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間（默認 DEFAULT） |
| `--fp` |  | 指定任務列表目錄路徑 |
