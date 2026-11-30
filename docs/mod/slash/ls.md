---
url: /mod/slash/ls.md
---
# x slash ls

列出所有已註冊的 slash command

## Examples

列出所有 slash command

```sh
x slash ls
```

以 TSV 格式輸出

```sh
x slash ls --tsv
```

只輸出命令名稱

```sh
x slash ls --word
```

## Usage

```sh
x slash ls [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tsv` | 以 TSV 格式輸出 |
| `--app` | 使用交互式應用界面 |
| `--word` | 只輸出命令名稱 |
| `--advise` | 以 name:desc 格式輸出，用於命令補全 |
