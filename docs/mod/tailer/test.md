---
url: /mod/tailer/test.md
---
# x tailer test

測試 tailer 的吞吐量和延遲性能

## Examples

示例: 默認測試 10000 條消息

```sh
x tailer test
```

示例: 測試 50000 條消息

```sh
x tailer test --count 50000
```

示例: 設置 GC 閾值為 20000 條消息

```sh
x tailer test --gc 20000
```

示例: 設置批量寫入大小為 500 條

```sh
x tailer test --batch-size 500
```

示例: 指定測試目錄為 /tmp/tailer_test

```sh
x tailer test --dir /tmp/tailer_test
```

示例: 在 Docker 容器中運行發送端測試

```sh
x tailer test --docker
```

示例: 使用 bash:3 鏡像測試

```sh
x tailer test --docker --docker-image bash:3
```

示例: 使用 bash:3 鏡像和 bash shell 測試

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## Usage

```sh
x tailer test [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--count` |  | 發送的消息數量，默認 10000 |
| `--dir` |  | 測試目錄路徑，默認 ./.tmp |
| `--batch-size` |  | 批量寫入文件的批次大小，默認 1000 |
| `--gc` |  | 隊列 GC 閾值，處理超過此值後輪換隊列文件，默認 10000 |
| `--docker-image` |  | Docker 鏡像名稱，默認 ubuntu |
| `--docker-shell` |  | Docker 容器內使用的 shell，默認 bash |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--docker` | 在 Docker 容器中運行發送端 |
