---
url: /mod/cron/service.md
---
# x cron service

管理 cron 守護進程


::: tip
守護進程意外停止？用 x cron service status 檢查，service log 查看日誌
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | 啓動 cron 守護進程 |
| [x cron service stop](#x-cron-service-stop) | 停止 cron 守護進程 |
| [x cron service restart](#x-cron-service-restart) | 重啓 cron 守護進程 |
| [x cron service status](#x-cron-service-status) | 查看 cron 守護進程狀態 |
| [x cron service log](#x-cron-service-log) | 查看 cron 守護進程日誌 |
| [x cron service run](#x-cron-service-run) | 前台運行 cron 守護進程（輸出重定向到日誌） |


### x cron service start

啓動 cron 守護進程


- **Usage**:

```sh
x cron service start
```

### x cron service stop

停止 cron 守護進程


- **Usage**:

```sh
x cron service stop
```

### x cron service restart

重啓 cron 守護進程


- **Usage**:

```sh
x cron service restart
```

### x cron service status

查看 cron 守護進程狀態


- **Usage**:

```sh
x cron service status
```

### x cron service log

查看 cron 守護進程日誌


- **Usage**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-n` |  | 輸出最後 N 行日誌 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-f` | 持續跟蹤日誌輸出 |


### x cron service run

前台運行 cron 守護進程（輸出重定向到日誌）


- **Usage**:

```sh
x cron service run
```