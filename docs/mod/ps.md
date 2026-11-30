---
url: /mod/ps.md
---
# x ps

ps 進程狀態查看工具，用於顯示當前系統中運行的進程信息。

支持交互式查看、多種格式輸出（CSV、JSON、TSV）等功能。

## Examples

Example: 以交互式 csv app 查看進程

```sh
x ps
```

Example: 使用 fzf 交互式查看進程

```sh
x ps fz
```

Example: 獲取當前進程啓動時間

```sh
x ps stime
```

Example: 獲取 PID 1234 的啓動時間

```sh
x ps stime 1234
```

Example: 以 CSV 格式輸出

```sh
x ps --csv
```

Example: 將 ps 數據轉換為 JSON 格式

```sh
ps -ef | x ps --tojson
```

Example: 以 JSON 格式輸出進程信息

```sh
x ps --json
```

Example: 將 ps aux 輸出轉換為 CSV

```sh
ps aux | x ps --tocsv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ps fz](/mod/ps/fz.md) | 使用 fzf 交互式查看進程 |
| [x ps stime](/mod/ps/stime.md) | 獲取進程啓動時間（時間戳） |
| [x ps tree](/mod/ps/tree.md) | 使用 BFS 遍歷顯示進程樹。

支持多種輸出格式，並可根據 stdout 自動檢測。 |
| [x ps monitor](/mod/ps/monitor.md) | 每秒輪詢單個進程的 CPU / 內存使用情況，最後輸出 YAML 摘要（cpu / rss_kb / threads 以及 Linux 下的 children，含 min/max/avg）。默認採樣 5 次；-c 0 表示持續運行直到 Ctrl-C 或進程退出。 |
| [x ps --tocsv](/mod/ps/--tocsv.md) | 將 ps 數據轉換成 CSV 格式 |
| [x ps --tojson](/mod/ps/--tojson.md) | 將 ps 數據轉換成 JSON 格式 |
