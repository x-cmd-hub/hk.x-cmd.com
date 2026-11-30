---
url: /mod/shortcut/enable.md
---
# x shortcut enable

啓用短名

## Examples

啓用名稱為 mac 的短名

```sh
x shortcut enable mac
```

在 darwin 系統下啓用 m 短名

```sh
x shortcut enable --platform darwin m
```

啓用所有 x-cmd 為 mac 的短名

```sh
x shortcut enable --by x-cmd mac
```

啓用 openai 類別下的所有短名

```sh
x shortcut enable --by category openai
```

## Usage

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | 僅啓用指定平台的短名 |
| `--by` |  | 按指定字段批量啓用 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | 啓用並設置短名（如未找到則執行 set） |


### x shortcut enable --set

啓用並設置短名（如未找到則執行 set）


- **Usage**:

```sh
x shortcut enable --set
```