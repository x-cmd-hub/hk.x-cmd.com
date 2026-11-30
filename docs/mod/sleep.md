---
url: /mod/sleep.md
---
# x sleep

暫停執行指定的時間，或安排週期性任務。

支持人類可讀的時間格式，如 1s、1m、1h、1d。

還提供 beacon 用於週期性輸出時間戳，以及 schd 用於定時執行命令。


::: tip 時間格式：s（秒）、m（分鐘）、h（小時）、d（天）
示例：30s、5m、2h、1d
:::


## Examples

示例：暫停 5 秒

```sh
x sleep 5s
```

示例：暫停 30 秒

```sh
x sleep 30s
```

示例：暫停 1 分鐘

```sh
x sleep 1m
```

示例：暫停 1 分鐘後執行命令

```sh
x sleep 1m echo "Hello"
```

示例：暫停 5 分鐘

```sh
x sleep 5m
```

示例：暫停 1 小時

```sh
x sleep 1h
```

示例：暫停 2 小時

```sh
x sleep 2h
```

示例：暫停 1 天

```sh
x sleep 1d
```

示例：暫停複合時間（1小時30分鐘）

```sh
x sleep 1h 30m
```

示例：每 5 秒輸出時間戳（無限循環）

```sh
x sleep beacon
```

示例：每秒輸出時間戳

```sh
x sleep beacon 1s
```

示例：每 10 秒輸出時間戳

```sh
x sleep beacon 10s
```

示例：每分鐘輸出時間戳

```sh
x sleep beacon 1m
```

示例：每 5 秒執行命令（無限循環）

```sh
x sleep schd -i 5s echo "tick"
```

示例：每 5 秒執行命令，共 10 次

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

示例：每分鐘運行 ls（無限循環）

```sh
x sleep schd -i 1m -- ls -la
```

示例：每 10 秒運行測試，共 5 次

```sh
x sleep schd -i 10s -n 5 -- make test
```

示例：每小時運行備份腳本

```sh
x sleep schd -i 1h -- backup.sh
```

示例：暫停後鏈式執行另一個命令

```sh
x sleep 5s && echo "Done"
```

示例：在循環中使用帶計數器

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sleep beacon](/mod/sleep/beacon.md) | 週期性輸出時間戳（無限循環，按 Ctrl-C 停止） |
| [x sleep schd](/mod/sleep/schd.md) | 按指定間隔定時執行命令 |
