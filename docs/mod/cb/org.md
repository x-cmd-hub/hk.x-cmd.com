---
url: /mod/cb/org.md
---
# x cb org

組織管理

## Examples

羅列當前用户參與的所有組織

```sh
x cb org ls
```

用交互式 UI 列出所有組織成員

```sh
x cb org membership ls --org x-cmd
```

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x cb org repo create <org_path>/<repo_name>
```

用交互式 UI 列出 x-cmd 組織下所有的倉庫

```sh
x cb org repo ls x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | 羅列所有組織 |
| [x cb org info](#x-cb-org-info) | 顯示組織信息 |
| [x cb org member](#x-cb-org-member) | 組織成員管理 |
| [x cb org repo](#x-cb-org-repo) | 組織倉庫管理 |


### x cb org ls

羅列所有組織


- **Examples**:

羅列當前用户參與的所有組織

```sh
x cb org ls
```

羅列 &lt;user&gt; 用户參與的所有組織

```sh
x cb org ls --user <user>
```

- **Usage**:

```sh
x cb org ls
```

### x cb org info

顯示組織信息


- **Examples**:

列出 x-cmd 組織的詳細信息

```sh
x cb org info x-cmd
```

- **Usage**:

```sh
x cb org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x cb org member

組織成員管理


- **Examples**:

用交互式 UI 列出所有組織成員

```sh
x cb org membership ls --org x-cmd
```

刪除 &lt;org&gt; 組織中的 &lt;user&gt; 成員

```sh
x cb org membership rm --org <org> <user>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | 交互式表格顯示組織成員關係 |
| [x cb org member ll](#x-cb-org-member-ll) | 羅列組織成員 |
| [x cb org member rm](#x-cb-org-member-rm) | 刪除組織成員 |


### x cb org member ls

交互式表格顯示組織成員關係


- **Examples**:

用交互式 UI 列出 x-cmd 組織的所有成員

```sh
x cb org membership ls --org x-cmd
```

- **Usage**:

```sh
x cb org member|membership ls
```

### x cb org member ll

羅列組織成員


- **Examples**:

用終端表格列出 x-cmd 組織的所有成員

```sh
x fjo org membership ll --org x-cmd
```

- **Usage**:

```sh
x cb org member|membership ll
```

### x cb org member rm

刪除組織成員


- **Examples**:

刪除 &lt;org&gt; 組織中的 &lt;user&gt; 成員

```sh
x cb org membership rm --org <org> <user>
```

- **Usage**:

```sh
x cb org member|membership rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x cb org repo

組織倉庫管理


- **Examples**:

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x cb org repo create <org_path>/<repo_name>
```

把 x-cmd 倉庫改為私人倉庫

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | 交互式表格顯示組織倉庫 |
| [x cb org repo ll](#x-cb-org-repo-ll) | 羅列組織倉庫列表 |
| [x cb org repo create](#x-cb-org-repo-create) | 創建組織倉庫 |
| [x cb org repo edit](#x-cb-org-repo-edit) | 修改組織倉庫信息 |


### x cb org repo ls

交互式表格顯示組織倉庫


- **Examples**:

用交互式 UI 列出 x-cmd 組織下所有的倉庫

```sh
x cb org repo ls x-cmd
```

- **Usage**:

```sh
x cb org repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x cb org repo ll

羅列組織倉庫列表


- **Examples**:

用終端表格列出 x-cmd 組織下所有的倉庫

```sh
x cb org repo ll x-cmd
```

- **Usage**:

```sh
x cb org repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x cb org repo create

創建組織倉庫


- **Examples**:

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x cb org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x cb org repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


### x cb org repo edit

修改組織倉庫信息


- **Examples**:

把 x-cmd 倉庫改為私人倉庫

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

把 x-cmd 倉庫重命名為 myrepo

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **Usage**:

```sh
x cb org repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
