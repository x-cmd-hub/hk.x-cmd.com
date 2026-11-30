---
url: /mod/pkg/path.md
---
# x pkg path

將包的 bin 目錄路徑加入當前環境的 PATH，僅在當前 shell 會話中啓用該包

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | 將指定 pkg 包註冊到當前環境中 |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | 將指定 pkg 包從當前環境中註銷 |
| [x pkg path add](#x-pkg-path-add) | 將指定 pkg 包註冊到當前環境中 |
| [x pkg path rm](#x-pkg-path-rm) | 將指定 pkg 包從當前環境中註銷 |


### x pkg path --activate

將指定 pkg 包註冊到當前環境中


- **Usage**:

```sh
x pkg path --activate [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


### x pkg path --deactivate

將指定 pkg 包從當前環境中註銷


- **Usage**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 標識名，默認 X |
| `--sphereroot` |  | sphere root 路徑，默認 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 包所匹配的系統以及 CPU 架構，格式為 &lt;os&gt;/&lt;arch&gt;，如 linux/x64 。若不指定則採用當前環境的系統以及 CPU 架構 |


### x pkg path add

將指定 pkg 包註冊到當前環境中


- **Usage**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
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


### x pkg path rm

將指定 pkg 包從當前環境中註銷


- **Usage**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
