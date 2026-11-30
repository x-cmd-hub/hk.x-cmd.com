---
url: /mod/cron.md
---
# x cron

輕量級 Cron 定時任務管理模組，支持添加、刪除、列表、匹配測試。

通過命名空間隔離任務，支持按命名空間設定時區。

支持標準 cron 時間格式（分鐘 小時 日 月 星期）。

每個任務以目錄形式存儲，包含 cron 表達式、cmd 命令及可選 desc 描述。


::: tip 三者分工：cron 是循環定時任務調度（cron mission，內含多個 job）；bgjob 是一次性後台任務（run and finish）；worker 是常駐後台進程管理（如守護服務）。
完整對比參見 x bgjob --help。
:::


## Examples

示例: 添加一個每5分鐘執行的帶描述任務

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

示例: 添加一個只執行一次的定時任務

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

示例: 列出所有任務

```sh
x cron ls
```

示例: 刪除任務

```sh
x cron rm myjob
```

示例: 測試當前時間是否匹配 cron 表達式

```sh
x cron match "*/5 * * * *"
```

示例: 測試指定時間是否匹配 cron 表達式

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

示例: 設置當前命名空間（DEFAULT）的調度時區

```sh
x cron tz Asia/Shanghai
```

示例: 啓動 cron 守護進程

```sh
x cron service start
```

示例: 前台調試指定命名空間的守護進程

```sh
x cron run --ns mynamespace
```

示例: 手動觸發一次任務補跑

```sh
x cron runonce
```

示例: 直接執行指定任務測試效果

```sh
x cron exec myjob
```

示例: 查看任務最近一次執行的詳情

```sh
x cron history myjob
```

示例: 查看指定時間戳的執行詳情

```sh
x cron history myjob 1715673705
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cron add](/mod/cron/add.md) | 添加一個 cron 任務 |
| [x cron rm](/mod/cron/rm.md) | 刪除指定任務 |
| [x cron ls](/mod/cron/ls.md) | 列出當前命名空間下的所有任務（TSV 格式：名稱 表達式 描述 一次性 上次開始 上次結束 上次狀態 上次退出碼 命令） |
| [x cron match](/mod/cron/match.md) | 測試指定時間是否匹配 cron 表達式（默認使用當前時間） |
| [x cron tz](/mod/cron/tz.md) | 配置任務調度時區（省略參數時查看當前配置） |
| [x cron run](/mod/cron/run.md) | 前台運行 cron 守護進程（循環執行，每分鐘檢查並運行匹配任務） |
| [x cron runonce](/mod/cron/runonce.md) | 立即執行當前時間匹配的所有任務（單次執行，不循環） |
| [x cron history](/mod/cron/history.md) | 查看任務的執行詳情（省略時間戳時顯示最近一次） |
| [x cron exec](/mod/cron/exec.md) | 直接執行指定任務的命令（忽略 cron 時間匹配，用於測試） |
| [x cron service](/mod/cron/service.md) | 管理 cron 守護進程 |
