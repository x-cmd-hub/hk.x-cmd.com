---
url: /mod/cowrie.md
---
# x cowrie

cowrie 模組是基於 docker 為 cowrie 提供快速啓動和管理功能的封裝模組，幫助用户輕鬆搭建並測試自己的蜜罐環境。

cowrie (https://github.com/cowrie/cowrie) 是一個開源的交互式蜜罐項目。它能模擬真實的 SSH 和 Telnet 服務環境，允許攻擊者在蜜罐中自由活動，並記錄其所有行為，以便後續分析攻擊者的攻擊模式和收集惡意代碼。

## Examples

使用默認配置創建並運行 cowrie 容器

```sh
x cowrie run
```

創建並運行一個名為 'test' 的 cowrie 容器

```sh
x cowrie run --name test
```

使用 ssh 連接到運行在 2223 端口的 cowrie 容器

```sh
x cowrie test
```

查看 cowrie 容器的運行日誌

```sh
x cowrie log
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cowrie run](/mod/cowrie/run.md) | 創建並運行 cowrie 容器 |
| [x cowrie test](/mod/cowrie/test.md) | 使用 ssh 連接到正在運行的 cowrie 容器 |
| [x cowrie log](/mod/cowrie/log.md) | 查看 cowrie 容器的日誌 |
| [x cowrie status](/mod/cowrie/status.md) | 查看 cowrie 容器的狀態信息 |
| [x cowrie stop](/mod/cowrie/stop.md) | 停止 cowrie 容器 |
| [x cowrie restart](/mod/cowrie/restart.md) | 重新啓動 cowrie 容器 |
