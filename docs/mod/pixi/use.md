---
url: /mod/pixi/use.md
---
# x pixi use

管理用户環境中的軟件包. 默認等同於 `x pixi use add <pkg> [pkg...]` `pixi global install <pkg> [pkg...]`

## Examples

在用户環境安裝 jq，等同於 `pixi global install jq`

```sh
x pixi use jq
```

在用户環境中安裝 fish 和 jq，等同於 `pixi global install fish jq`

```sh
x pixi use fish jq
```

在用户環境中卸載軟件包，等同於 `pixi global uninstall`

```sh
x pixi use rm jq
```

## Usage

```sh
x pixi use [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包名 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | 在用户環境安裝軟件包, 等同於 `pixi global install` |
| [x pixi use ls](#x-pixi-use-ls) | 列出在用户環境安裝的軟件包, 等同於 `pixi global ls` |
| [x pixi use rm](#x-pixi-use-rm) | 在用户環境中卸載軟件包，等同於 `pixi global uninstall` |


### x pixi use add

在用户環境安裝軟件包, 等同於 `pixi global install`


- **Usage**:

```sh
x pixi use add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包名 |


### x pixi use ls

列出在用户環境安裝的軟件包, 等同於 `pixi global ls`


- **Usage**:

```sh
x pixi use ls
```

### x pixi use rm

在用户環境中卸載軟件包，等同於 `pixi global uninstall`


- **Usage**:

```sh
x pixi use rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包名 |
