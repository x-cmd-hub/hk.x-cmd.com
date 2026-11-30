---
url: /mod/env/gc.md
---
# x env gc

在不影響正在使用的 pkg 或者其依賴的前提下, 卸載pkg(如果在參數中指定), 同時盡力而為地移除未被任何軟件包引用的孤立軟件包以釋放磁盤空間。

## Examples

交互式選擇指定 pkg 包進行垃圾回收

```sh
x env gc
```

刪除 yq,jq 並刪除其他可回收的包

```sh
x env gc yq jq
```

## Usage

```sh
x env gc|cleanup [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 包名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--force` | 強制執行回收機制 |
