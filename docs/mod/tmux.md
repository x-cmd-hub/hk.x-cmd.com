---
url: /mod/tmux.md
---
# x tmux

對 tmux 的常用操作進行封裝與增強，提供更友好的命令接口與默認行為，簡化會話（session）、窗口（window）和窗格（pane）的創建、管理與切換。


::: info 已繼承 'tmux' 參數選項與指令.
可通過 `tmux --help` 命令查看更多信息.
:::

::: tip
不帶參數或 `:session` 都走 quickenter —— 不存在自動創建，存在直接 attach。
:::


## Usage

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--setup` | 初始化 x-cmd tmux 配置（首次使用執行一次） |
| `--clear` | 從 ~/.tmux.conf 移除 x-cmd 引導行 |
| `--man` | 查看 tmux 手冊 |
| `--runmain` | 把剩餘參數原樣透傳給系統 tmux |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tmux :](/mod/tmux/:.md) | 快速進入 tmux 會話 (e.g `:<session>`) |
| [x tmux load](/mod/tmux/load.md) | 從 JSON/YAML 配置文件加載 tmux 佈局（默認查找 ws.{yml,json} / tmux.{yml,json}） |
| [x tmux theme](/mod/tmux/theme.md) | tmux 主題管理（ls / use / unuse / current / --app） |
| [x tmux msg](/mod/tmux/msg.md) | 簡寫：原生 tmux 的 display-message |
| [x tmux pop](/mod/tmux/pop.md) | 簡寫：原生 tmux 的 display-popup |
| [x tmux src](/mod/tmux/src.md) | 簡寫：原生 tmux 的 source-file |
| [x tmux prompt](/mod/tmux/prompt.md) | 簡寫：原生 tmux 的 command-prompt |
| [x tmux confirm](/mod/tmux/confirm.md) | 簡寫：原生 tmux 的 confirm-before |
