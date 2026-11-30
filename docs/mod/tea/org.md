---
url: /mod/tea/org.md
---
# x tea org

組織管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | 羅列用户參與的所有組織 |
| [x tea org info](#x-tea-org-info) | 顯示組織詳細信息 |
| [x tea org member](#x-tea-org-member) | 組織成員管理 |
| [x tea org repo](#x-tea-org-repo) | 列出所有倉庫 |


### x tea org ls

羅列用户參與的所有組織


- **Usage**:

```sh
x tea org ls
```

### x tea org info

顯示組織詳細信息


- **Examples**:

列出 x-cmd 組織的詳細信息

```sh
x tea org info x-cmd
```

- **Usage**:

```sh
x tea org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x tea org member

組織成員管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | 交互式表格顯示組織成員關係 |
| [x tea org member ll](#x-tea-org-member-ll) | 羅列組織成員 |
| [x tea org member rm](#x-tea-org-member-rm) | 刪除組織成員 |


### x tea org member ls

交互式表格顯示組織成員關係


- **Examples**:

用交互式 UI 列出所有組織成員

```sh
x tea org membership ls --org mnnnx
```

- **Usage**:

```sh
x tea org member|membership ls
```

### x tea org member ll

羅列組織成員


- **Examples**:

用終端表格列出所有組織成員

```sh
x tea org membership ll --org mnnnx
```

- **Usage**:

```sh
x tea org member|membership ll
```

### x tea org member rm

刪除組織成員


- **Usage**:

```sh
x tea org member|membership rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x tea org repo

列出所有倉庫


- **Examples**:

用交互式 UI ，列出 x-cmd 組織下所有私有的倉庫

```sh
x tea org repo ls x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | 交互式表格顯示組織倉庫 |
| [x tea org repo ll](#x-tea-org-repo-ll) | 羅列組織倉庫列表 |
| [x tea org repo create](#x-tea-org-repo-create) | 創建組織倉庫 |


### x tea org repo ls

交互式表格顯示組織倉庫


- **Usage**:

```sh
x tea org repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x tea org repo ll

羅列組織倉庫列表


- **Usage**:

```sh
x tea org repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x tea org repo create

創建組織倉庫


- **Examples**:

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x tea org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x tea org repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |
