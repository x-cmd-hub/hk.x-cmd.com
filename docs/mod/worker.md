---
url: /mod/worker.md
---
# x worker

後台 Worker 進程管理模組，支持啓動、停止、查詢、存活檢查、列表查看。

通過命名空間和名稱隔離不同 Worker，使用進程指紋驗證存活狀態。


::: tip 三者分工：worker 是常駐後台進程管理（如守護服務）；bgjob 是一次性後台任務（run and finish）；cron 是循環定時任務調度。
完整對比參見 x bgjob --help。
:::


## Examples

示例: 啓動一個名為 mytask 的後台 Worker

```sh
x worker run --name mytask -- my_command arg1
```

示例: 關閉名為 mytask 的後台 Worker

```sh
x worker stop --name mytask
```

示例: 檢查 Worker 是否存活

```sh
x worker isalive --name mytask
```

示例: 查看 Worker 信息（PID、啓動時間、狀態）

```sh
x worker info --name mytask
```

示例: 列出所有 Worker

```sh
x worker ls
```

示例: 在自定義命名空間中啓動 Worker

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x worker run](/mod/worker/run.md) | 啓動一個後台 Worker 進程 |
| [x worker stop](/mod/worker/stop.md) | 關閉指定 Worker 進程並清理狀態文件 |
| [x worker isalive](/mod/worker/isalive.md) | 檢查指定 Worker 進程是否仍在運行 |
| [x worker info](/mod/worker/info.md) | 顯示 Worker 詳細信息 |
| [x worker ls](/mod/worker/ls.md) | 列出所有 Worker |
