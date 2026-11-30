---
url: /mod/pkg/link.md
---
# x pkg link

將包的 shim 可執行文件軟鏈接到 pkg 的公共 bin 目錄（該目錄已在全局 PATH 中），全局持久啓用該包

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | 將指定 pkg 包註冊到全局環境中 |
| [x pkg link rm](#x-pkg-link-rm) | 將指定 pkg 包從全局環境中註銷 |
| [x pkg link exist](#x-pkg-link-exist) | 檢查指定 pkg 包是否已註冊到全局環境 |
| [x pkg link ls](#x-pkg-link-ls) | 列出註冊到全局環境的 pkg 包 |


### x pkg link add

將指定 pkg 包註冊到全局環境中


- **Usage**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 包名 |
| `#2` | 包的版本，若不指定則使用默認版本 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sociality` |  | 設置指定 pkg 包的 sociality，[app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


### x pkg link rm

將指定 pkg 包從全局環境中註銷


- **Usage**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 包名 |
| `#2` | 包的版本，若不指定則使用默認版本 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


### x pkg link exist

檢查指定 pkg 包是否已註冊到全局環境


- **Usage**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 包名 |
| `#2` | 包的版本，若不指定則使用默認版本 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


### x pkg link ls

列出註冊到全局環境的 pkg 包


- **Usage**:

```sh
x pkg link ls [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |
