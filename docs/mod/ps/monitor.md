---
url: /mod/ps/monitor.md
---
# x ps monitor

每秒輪詢單個進程的 CPU / 內存使用情況，最後輸出 YAML 摘要（cpu / rss_kb / threads 以及 Linux 下的 children，含 min/max/avg）。默認採樣 5 次；-c 0 表示持續運行直到 Ctrl-C 或進程退出。

## Examples

Example: 監控 PID 1234，默認採樣 5 次

```sh
x ps monitor 1234
```

Example: 採樣 60 次（約 1 分鐘）

```sh
x ps monitor --count 60 1234
```

Example: 持續採樣，按 Ctrl-C 退出

```sh
x ps monitor --count 0 1234
```

## Usage

```sh
x ps monitor <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 目標進程 ID |
