---
url: /mod/env/upgrade.md
---
# x env upgrade

升級用户環境中的指定包到 'default' 版本。底層調用 `x pkg upgrade`。

## Examples

將用户環境中設置的所有包升級到 default 版本

```sh
x env upgrade --all
```

將用户環境中設置的 jq、yq 和 fzf 軟件包升級到 default 版本

```sh
x env upgrade jq yq fzf
```

## Usage

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | pkg 應用及其版本，格式：&lt;軟件包名&gt;[=&lt;要升級的版本號&gt;] |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env upgrade --all](#x-env-upgrade-all) | 升級全局環境中設置的所有包的版本 |


### x env upgrade --all

升級全局環境中設置的所有包的版本


- **Usage**:

```sh
x env upgrade --all
```