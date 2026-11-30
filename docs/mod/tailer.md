---
url: /mod/tailer.md
---
# x tailer

為 Agent 設計的消息隊列框架。



支持多 writer 單 reader 模式，用於 A2A (Agent to Agent) 場景的消息通信。


::: tip 使用 run 啓動消息監聽，使用 send 發送消息。
設置 ___X_CMD_TAILER_HANDLE 環境變量自定義消息處理器。
:::


## Examples

示例: 啓動消息隊列監聽

```sh
x tailer run /tmp/mq
```

示例: 發送消息到隊列

```sh
x tailer send /tmp/mq "hello world"
```

示例: 設置 GC 閾值為 20000 條消息

```sh
x tailer run --gc 20000 /tmp/mq
```

示例: 查詢待處理消息數量

```sh
x tailer pending /tmp/mq
```

示例: 訂閲 mymq 隊列到訂閲目錄

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

示例: 一次性訂閲，發佈一次後自動取消

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

示例: 取消訂閲 mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

示例: 向所有訂閲者發佈消息

```sh
x tailer pub /tmp/subscriptions
```

示例: 向一次性訂閲者發佈消息

```sh
x tailer pub --once /tmp/subscriptions
```

示例: 測試 10000 條消息的吞吐量和延遲

```sh
x tailer test --count 10000
```

示例: 在 Docker 容器中運行發送端測試

```sh
x tailer test --docker 10000
```

示例: 使用 bash:3 鏡像和 sh shell 測試

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tailer run](/mod/tailer/run.md) | 啓動消息隊列監聽，持續讀取並處理消息 |
| [x tailer send](/mod/tailer/send.md) | 向消息隊列發送消息 |
| [x tailer pending](/mod/tailer/pending.md) | 查詢消息隊列中待處理的消息數量 |
| [x tailer stop](/mod/tailer/stop.md) | 停止正在運行的消息隊列監聽 |
| [x tailer sub](/mod/tailer/sub.md) | 訂閲消息到指定隊列 |
| [x tailer unsub](/mod/tailer/unsub.md) | 取消訂閲 |
| [x tailer pub](/mod/tailer/pub.md) | 向所有訂閲者發佈消息 |
| [x tailer test](/mod/tailer/test.md) | 測試 tailer 的吞吐量和延遲性能 |
| [x tailer sublist](/mod/tailer/sublist.md) | 列出所有訂閲者 |
| [x tailer service](/mod/tailer/service.md) | 管理網關服務 |
