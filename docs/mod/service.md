---
url: /mod/service.md
---
# x service

管理系統服務的啓動、停止、重啓、狀態查看等操作。

支持查看服務日誌、檢查服務存活狀態、暫停/恢復服務等功能。


::: tip 服務名可以帶或不帶 .service 後綴。
使用 log 子命令可以查看服務的實時日誌輸出。
:::


## Examples

示例: 啓動 nginx 服務

```sh
x service start nginx
```

示例: 停止 nginx 服務

```sh
x service stop nginx
```

示例: 重啓 nginx 服務

```sh
x service restart nginx
```

示例: 查看 nginx 服務狀態

```sh
x service status nginx
```

示例: 查看 nginx 服務日誌

```sh
x service log nginx
```

示例: 檢查 nginx 服務是否存活

```sh
x service isalive nginx
```

示例: 暫停 nginx 服務

```sh
x service pause nginx
```

示例: 恢復 nginx 服務

```sh
x service resume nginx
```

示例: 註冊 myservice 開機自啓動

```sh
x service install myservice
```

示例: 取消 myservice 開機自啓動

```sh
x service uninstall myservice
```

## Usage

```sh
x service [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 服務名稱 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x service start](/mod/service/start.md) | 啓動指定服務 |
| [x service stop](/mod/service/stop.md) | 停止指定服務 |
| [x service restart](/mod/service/restart.md) | 重啓指定服務 |
| [x service status](/mod/service/status.md) | 查看服務狀態 |
| [x service log](/mod/service/log.md) | 查看服務日誌 |
| [x service isalive](/mod/service/isalive.md) | 檢查服務是否存活運行 |
| [x service pause](/mod/service/pause.md) | 暫停服務 |
| [x service resume](/mod/service/resume.md) | 恢復暫停的服務 |
| [x service rm](/mod/service/rm.md) | 移除服務 |
| [x service install](/mod/service/install.md) | 註冊開機自啓動（生成 launchd plist 或 systemd unit） |
| [x service uninstall](/mod/service/uninstall.md) | 取消開機自啓動 |
