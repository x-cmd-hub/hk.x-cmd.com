---
url: /mod/docker/snapx.md
---
# x docker snapx

以交互方式進入指定的容器，並執行命令

## Examples

啓動名為 xal-jq 的容器並進入交互式 shell。

```sh
x docker snapx --name xal-jq
```

## Usage

```sh
x docker snapx [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要在容器中執行的命令（如 sh、bash） |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--name`, `-n` |  | 指定要進入的容器名稱。 |
| `--env`, `-e` |  | 設置傳入容器的環境變量，格式為 KEY=VALUE。 |
| `--ws` |  | 設置容器使用的工作空間路徑（即主機目錄掛載點）。 |
| `--user` |  | 指定容器中運行命令的用户（如 root、nobody 等）。 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pwd` | 設置容器內的工作目錄，默認繼承當前路徑。 |
| `--root`, `-r` | 以 root 身份運行容器中的命令，等同於 `--user root`。 |
