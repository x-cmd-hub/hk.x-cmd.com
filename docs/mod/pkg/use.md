---
url: /mod/pkg/use.md
---
# x pkg use

將指定包設置到全局環境使用

## Examples

設置在全局環境中使用 node

```sh
x pkg use node
```

設置在全局環境中使用 1.17.13版本的 go、pypy3.9-v7.3.9 版本的 python 和 v18.12.0版本的 node

```sh
x pkg use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

## Usage

```sh
x pkg use [OPTIONS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | pkg 應用及其版本，格式：&lt;軟件包名&gt;[=&lt;版本號&gt;] |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg use --upgrade](#x-pkg-use-upgrade) | 升級全局環境中設置的指定包的版本，默認升級到 'default' 版本 |


### x pkg use --upgrade

升級全局環境中設置的指定包的版本，默認升級到 'default' 版本


- **Examples**:

將全局環境中設置的所有包升級到 default 版本

```sh
x pkg use --upgrade --all
```

將全局環境中設置的 jq、yq 和 fzf 軟件包升級到 default 版本

```sh
x pkg use --upgrade jq yq fzf
```

- **Usage**:

```sh
x pkg use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | pkg 應用及其版本，格式：&lt;軟件包名&gt;[=&lt;要升級的版本號&gt;] |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x pkg use --upgrade --all](#x-pkg-use-upgrade-all) | 升級全局環境中設置的所有包的版本 |


### x pkg use --upgrade --all

升級全局環境中設置的所有包的版本


- **Usage**:

```sh
x pkg use --upgrade --all
```