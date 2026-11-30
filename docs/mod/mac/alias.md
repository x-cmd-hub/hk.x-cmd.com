---
url: /mod/mac/alias.md
---
# x mac alias

設置 `x mac` 命令的別名

## Examples

啓用別名功能, 設為 mcli, 以後可以使用 mcli 代替 x mac

```sh
x mac alias enable mcli
```

啓用別名功能, 不提供參數, 則默認為 m, 以後可以使用 m 代替 x mac

```sh
x mac alias enable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | 查看當前 `x mac` 命令的別名狀態 |
| [x mac alias enable](#x-mac-alias-enable) | 為 `x mac` 命令設置別名並啓用設置的別名 |
| [x mac alias disable](#x-mac-alias-disable) | 禁用設置的別名 |


### x mac alias status

查看當前 `x mac` 命令的別名狀態


- **Usage**:

```sh
x mac alias status
```

### x mac alias enable

為 `x mac` 命令設置別名並啓用設置的別名


- **Usage**:

```sh
x mac alias enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 別名 |


### x mac alias disable

禁用設置的別名


- **Usage**:

```sh
x mac alias disable
```