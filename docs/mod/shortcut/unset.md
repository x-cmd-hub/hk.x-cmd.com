---
url: /mod/shortcut/unset.md
---
# x shortcut unset

刪除短名

## Examples

刪除名稱為 mac 的短名

```sh
x shortcut unset mac
```

刪除 darwin 系統下的 m 短名

```sh
x shortcut unset --platform darwin m
```

刪除所有 x-cmd 字段為 mac 的短名

```sh
x shortcut unset --by x-cmd mac
```

刪除所有指向 `ls -lah` 命令的短名

```sh
x shortcut unset --by cmd 'ls -lah'
```

刪除 openai 類別下的所有短名

```sh
x shortcut unset --by category openai
```

## Usage

```sh
x shortcut unset [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | 僅刪除指定平台的短名配置 |
| `--by` |  | 按指定字段搜索刪除 |
