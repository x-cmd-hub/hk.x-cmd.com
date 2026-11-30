---
url: /mod/abox/cmdi.md
---
# x abox cmdi

在容器中執行命令（交互式）


::: tip 在指定容器中交互式執行命令，分配 TTY。
如果不指定命令，默認執行 bash。

如果不指定容器名稱，默認使用名為 "abox-0" 的容器。
:::


## Examples

在 mybox 容器中啓動交互式 bash

```sh
x abox cmdi -n mybox bash
```

在默認容器中以 root 啓動交互式 bash

```sh
x abox cmdi -r bash
```

## Usage

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要執行的命令 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-n`, `--name` |  | 容器名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-r`, `--root` | 以 root 用户執行命令 |
