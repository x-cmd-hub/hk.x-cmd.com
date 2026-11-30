---
url: /mod/worker/stop.md
---
# x worker stop

關閉指定 Worker 進程並清理狀態文件


::: tip
進程卡住不退？調大 --timeout（默認 3 秒），超時後自動 SIGKILL；日誌和命令文件不受影響
:::


## Usage

```sh
x worker stop [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間 |
| `--name` |  | 指定 Worker 名稱 |
| `--timeout` |  | SIGTERM 等待超時秒數 |
