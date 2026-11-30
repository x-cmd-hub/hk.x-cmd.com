---
url: /mod/cb/team.md
---
# x cb team

團隊管理

## Examples

創建一個允許訪問代碼的團隊

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

列出團隊的所有倉庫

```sh
x cb team repo ls --id <team_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | 羅列當前用户或組織的團隊 |
| [x cb team info](#x-cb-team-info) | 獲取團隊詳細信息 |
| [x cb team create](#x-cb-team-create) | 創建團隊 |
| [x cb team edit](#x-cb-team-edit) | 編輯團隊 |
| [x cb team rm](#x-cb-team-rm) | 刪除團隊 |
| [x cb team repo](#x-cb-team-repo) | 管理組織團隊倉庫 |
| [x cb team member](#x-cb-team-member) | 團隊成員管理 |


### x cb team ls

羅列當前用户或組織的團隊


- **Examples**:

羅列當前用户的團隊

```sh
x cb team ls
```

羅列 &lt;org_path&gt; 組織的團隊

```sh
x cb team ls --org <org_path>
```

- **Usage**:

```sh
x cb team ls
```

### x cb team info

獲取團隊詳細信息


- **Usage**:

```sh
x cb team info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊 ID |


### x cb team create

創建團隊


- **Examples**:

創建一個允許訪問代碼的團隊

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Usage**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊名稱 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | 允許訪問的倉庫部分 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;path&gt; | 組織路徑 |
| `--description` &lt;desc&gt; | 團隊描述 |
| `--units_map` &lt;json&gt; | 倉庫部分 (--units 參數) 所對應的權限 |
| `--permission` &lt;permission&gt; | 團隊的訪問權限 |
| `--can_create_org_repo` | 成員可以在組織中創建倉庫 |
| `--includes_all_repositories` | 團隊可以訪問所有倉庫 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x cb team edit

編輯團隊


- **Usage**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊 ID |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | 允許訪問的倉庫部分 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` &lt;name&gt; | 團隊名稱 |
| `--description` &lt;desc&gt; | 團隊描述 |
| `--units_map` &lt;json&gt; | 倉庫部分 (--units 參數) 所對應的權限 |
| `--permission` &lt;permission&gt; | 團隊的訪問權限 |
| `--can_create_org_repo` | 成員可以在組織中創建倉庫 |
| `--includes_all_repositories` | 團隊可以訪問所有倉庫 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x cb team rm

刪除團隊


- **Usage**:

```sh
x cb team rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊名(team slug) |


### x cb team repo

管理組織團隊倉庫


- **Examples**:

列出團隊的所有倉庫

```sh
x cb team repo ls --id <team_id>
```

將已有存儲庫 &lt;repo&gt; 添加到團隊

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | 列出團隊的所有倉庫 |
| [x cb team repo add](#x-cb-team-repo-add) | 將已有存儲庫添加到團隊 |
| [x cb team repo rm](#x-cb-team-repo-rm) | 從組織團隊中移除倉庫 |


### x cb team repo ls

列出團隊的所有倉庫


- **Usage**:

```sh
x cb team repo ls
```

### x cb team repo add

將已有存儲庫添加到團隊


- **Examples**:

將已有存儲庫 &lt;repo&gt; 添加到團隊

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Usage**:

```sh
x cb team repo add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名 |


### x cb team repo rm

從組織團隊中移除倉庫


- **Usage**:

```sh
x cb team repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名 |


### x cb team member

團隊成員管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | 交互式表格顯示組織成員關係 |
| [x cb team member add](#x-cb-team-member-add) | 添加團隊成員 |
| [x cb team member info](#x-cb-team-member-info) | 顯示團隊成員信息 |
| [x cb team member rm](#x-cb-team-member-rm) | 刪除團隊成員 |


### x cb team member ls

交互式表格顯示組織成員關係


- **Examples**:

用交互式 UI 列出所有團隊成員

```sh
x cb team member ls --team x-cmd/yy
```

- **Usage**:

```sh
x cb team member ls
```

### x cb team member add

添加團隊成員


- **Usage**:

```sh
x cb team member add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户名 |
| `#n` |  |


### x cb team member info

顯示團隊成員信息


- **Usage**:

```sh
x cb team member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户名 |


### x cb team member rm

刪除團隊成員


- **Usage**:

```sh
x cb team member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户名 |
| `#n` |  |
