---
url: /mod/shortcut/disable.md
---
# x shortcut disable

禁用短名

## Examples

禁用名稱為 mac 的短名

```sh
x shortcut disable mac
```

在 darwin 系統下禁用 m 短名

```sh
x shortcut disable --platform darwin m
```

按名稱字段禁用 m 短名

```sh
x shortcut disable --by word m
```

禁用所有 x-cmd 為 mac 的短名

```sh
x shortcut disable --by x-cmd mac
```

禁用所有指向 `ls -lah` 命令的短名

```sh
x shortcut disable --by cmd 'ls -lah'
```

禁用 openai 類別下的所有短名

```sh
x shortcut disable --by category openai
```

## Usage

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | 僅禁用指定平台的短名 |
| `--by` |  | 按指定字段批量禁用 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | 禁用並設置短名（如未找到則執行 set） |


### x shortcut disable --set

禁用並設置短名（如未找到則執行 set）


- **Usage**:

```sh
x shortcut disable --set
```