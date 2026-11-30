---
url: /mod/shortcut/rename.md
---
# x shortcut rename

重命名短名

## Examples

將 m 重命名為 mcli

```sh
x shortcut rename m mcli
```

在 darwin 系統下將 m 重命名為 mcli

```sh
x shortcut rename --platform darwin m mcli
```

## Usage

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 原短名 |
| `#2` | 新短名 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | 僅重命名指定平台的短名 |
