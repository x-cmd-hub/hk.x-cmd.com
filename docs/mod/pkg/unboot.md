---
url: /mod/pkg/unboot.md
---
# x pkg unboot

清除 pkg 模組為包設置的環境變量

## Examples

清除 pkg 模組為 node 設置的環境變量

```sh
x pkg unboot node
```

## Usage

```sh
x pkg unboot [OPTIONS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 包名 |
| `#2` | 包的版本，若不指定則使用默認版本 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |
