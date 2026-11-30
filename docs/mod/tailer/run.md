---
url: /mod/tailer/run.md
---
# x tailer run

啓動消息隊列監聽，持續讀取並處理消息

## Usage

```sh
x tailer run [OPTIONS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 消息隊列文件夾路徑 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--gc` |  | 垃圾回收閾值，處理超過此值後輪換隊列文件 |
