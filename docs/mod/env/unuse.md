---
url: /mod/env/unuse.md
---
# x env unuse

從用户環境中移除指定包。底層調用 `x pkg unuse`。

## Examples

取消 `use` 使用的 bun 和 go

```sh
x env unuse bun go
```

## Usage

```sh
x env unuse [OPTIONS] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | pkg 應用及其版本，格式：&lt;軟件包名&gt;=&lt;版本號&gt; |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |
