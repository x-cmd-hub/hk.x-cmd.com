---
url: /mod/pkg/try.md
---
# x pkg try

將指定包設置在當前 shell 會話環境中嘗試使用

## Examples

在當前 shell 的會話中使用默認版本的 jq

```sh
x pkg try jq
```

在當前 shell 的會話中使用默認版本的 bun 和 1.17.13 版本的 go

```sh
x pkg try bun go=1.17.13
```

## Usage

```sh
x pkg try [OPTIONS] <#n>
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
