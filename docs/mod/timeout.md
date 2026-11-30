---
url: /mod/timeout.md
---
# x timeout

`timeout` 命令的便攜封裝，自動處理 busybox/cosmo 回退。

支持信號選擇、超時後強制終止、詳細模式、前台模式和保留退出狀態。


::: tip
如果需要對 shell 函數設置超時（而非外部命令），請使用 `tmo` 模組
:::

::: tip
時間格式：1s、1m、1h、1d（秒、分、時、天）
:::

::: tip
如果命令在超時前完成，退出碼為命令本身的退出狀態
:::


## Examples

示例: 以 10 秒超時運行命令

```sh
x timeout 10s command arg1 arg2
```

示例: 以 30 秒超時運行腳本，發送 TERM 信號

```sh
x timeout -s TERM 30s ./script.sh
```

示例: 以 30 秒超時運行腳本，超時後 5 秒強制終止

```sh
x timeout -k 5s 30s ./script.sh
```

示例: 超時運行命令，顯示詳細信息

```sh
x timeout --verbose 10s ping example.com
```

示例: 超時運行命令，保留命令的退出狀態

```sh
x timeout --preserve-status 60s some_command
```

## Usage

```sh
x timeout [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | 指定超時時要發送的信號 |
| `-k`, `--kill-after` |  | 超時後等待一定時間再強制殺死進程 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--verbose`, `-v` | 顯示詳細輸出 |
| `--preserve-status` | 保留命令的退出狀態（即使超時） |
