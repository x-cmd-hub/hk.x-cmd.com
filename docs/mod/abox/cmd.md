---
url: /mod/abox/cmd.md
---
# x abox cmd

在容器中執行命令（非交互式）


::: tip 在指定容器中執行命令，不分配 TTY。
如果不指定命令，默認執行 bash。

如果不指定容器名稱，默認使用名為 "abox-0" 的容器。
:::


## Examples

在 mybox 容器中執行 ls -la

```sh
x abox cmd -n mybox ls -la
```

在默認容器中以 root 執行 apt update

```sh
x abox cmd -r apt update
```

## Usage

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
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
