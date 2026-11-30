---
url: /mod/eget/use.md
---
# x eget use

安裝 binary 到 ~/.local/bin


::: tip
無需先 snap，use 會自動下載並安裝。如果已有 snap 緩存則直接使用。
:::


## Examples

用裸名安裝（自動反查 jqlang/jq）

```sh
x eget use jq
```

用 owner/repo 安裝

```sh
x eget use BurntSushi/ripgrep
```

安裝指定版本

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

安裝到指定目錄

```sh
x eget use --to /usr/local/bin cli/cli
```

覆蓋已存在的同名 binary

```sh
x eget use --force fzf
```

## Usage

```sh
x eget use [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--to` |  | 目標目錄（默認 ~/.local/bin） |
| `-t`, `--tag` |  | 指定 release 版本標籤 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--force` | 覆蓋已存在的文件 |
