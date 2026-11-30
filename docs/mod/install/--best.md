---
url: /mod/install/--best.md
---
# x install --best

根據優先級自動選擇最佳安裝方法

## Examples

自動選擇最佳方式安裝 bun

```sh
x install --best bun
```

打印安裝 bun 的最佳命令但不執行

```sh
x install --best --printcmd bun
```

優先使用 brew 安裝 bun，其次 xpkg

```sh
x install --best --priority brew,xpkg bun
```

使用最佳方式批量安裝

```sh
x install --best bun vim
```

## Usage

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要安裝的軟件名 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | 逗號分隔的工具優先級列表（如 brew,apt,uv） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--printcmd`, `--dry-run` | 打印最佳安裝命令但不執行 |
