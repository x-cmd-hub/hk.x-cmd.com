---
url: /mod/pkg/ls.md
---
# x pkg ls

列出所有已下載軟件

## Examples

列出已安裝的包及其版本號

```sh
x pkg ls
```

列出 java 所有可供下載的版本

```sh
x pkg ls -a java
```

列出已下載的 node 版本

```sh
x pkg ls -i node
```

## Usage

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-a`, `--all` |  | 列出可供下載的軟件或版本 |
| `-d`, `--downloaded` |  | 列出所有已下載的候選項和版本 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-i`, `--installed` | 列出所有已安裝的候選項和版本 |
