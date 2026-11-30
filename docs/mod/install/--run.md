---
url: /mod/install/--run.md
---
# x install --run

運行安裝命令安裝軟件（默認交互式選擇）

## Examples

交互式選擇並運行 Git 的安裝命令

```sh
x install git
```

自動使用 brew 安裝 jq

```sh
x install --auto brew/jq
```

自動選擇最佳方式安裝 bun

```sh
x install --auto best/bun
```

## Usage

```sh
x install --run [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 軟件名，或帶前綴格式如 brew/jq、sys/git、best/bun |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--auto` | 根據前綴自動路由（brew/*、apt/*、npm/*、sys/*、best/* 等） |
