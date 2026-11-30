---
url: /mod/endlessh.md
---
# x endlessh

endlessh 模組是基於 Docker 為 endlessh-go 提供快速啓動和管理功能的封裝模組。

endlessh-go (https://github.com/shizunge/endlessh-go) 是一個基於 Go 語言實現的蜜罐工具，它繼承了 endlessh 的強大特性，例如，通過延遲響應使惡意掃描工具或自動化攻擊腳本處於掛起狀態，以此消耗攻擊者的時間和資源。

不同於 endlessh，它可以導出 Prometheus 指標和 Grafana 儀表板，為用户提供更為直觀的攻擊源可視化功能（需要使用可視化儀表板的用户，可以在 endlessh-go 的 Github 倉庫中找到詳細的步驟）。

## Examples

使用默認配置創建並運行 endlessh 容器

```sh
x endlessh run
```

創建並運行一個名為 'test' 的 endlessh 容器

```sh
x endlessh run --name test
```

使用 ssh 連接到運行在 2222 端口的 endlessh 容器

```sh
x endlessh test
```

查看 endlessh 容器的運行日誌

```sh
x endlessh log
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x endlessh run](/mod/endlessh/run.md) | 創建並運行 endlessh 容器 |
| [x endlessh test](/mod/endlessh/test.md) | 使用 ssh 連接到正在運行的 endlessh 容器 |
| [x endlessh log](/mod/endlessh/log.md) | 查看 endlessh 容器的運行日誌 |
| [x endlessh status](/mod/endlessh/status.md) | 查看 endlessh 容器的狀態信息 |
| [x endlessh stop](/mod/endlessh/stop.md) | 停止 endlessh 容器 |
| [x endlessh restart](/mod/endlessh/restart.md) | 重新啓動 endlessh 容器 |
