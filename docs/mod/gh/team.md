---
url: /mod/gh/team.md
---
# x gh team

團隊管理

## Examples

羅列當前用户的團隊

```sh
x gh team ls
```

羅列 &lt;org_path&gt; 組織的團隊

```sh
x gh team ls --org <org_path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | 羅列當前用户或組織的團隊 |
| [x gh team info](#x-gh-team-info) | 獲取團隊詳細信息 |
| [x gh team create](#x-gh-team-create) | 創建團隊 |
| [x gh team edit](#x-gh-team-edit) | 編輯團隊 |
| [x gh team rm](#x-gh-team-rm) | 刪除團隊 |
| [x gh team child](#x-gh-team-child) | 羅列指定團隊的子團隊 |
| [x gh team repo](#x-gh-team-repo) | 管理組織團隊倉庫 |


### x gh team ls

羅列當前用户或組織的團隊


- **Examples**:

羅列當前用户的團隊

```sh
x gh team ls
```

羅列 &lt;org_path&gt; 組織的團隊

```sh
x gh team ls --org <org_path>
```

- **Usage**:

```sh
x gh team ls
```

### x gh team info

獲取團隊詳細信息


- **Usage**:

```sh
x gh team info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊名(team slug) |


### x gh team create

創建團隊


- **Usage**:

```sh
x gh team create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊名稱 |


### x gh team edit

編輯團隊


- **Usage**:

```sh
x gh team edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標修改團隊名稱(team slug) |


### x gh team rm

刪除團隊


- **Usage**:

```sh
x gh team rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊名(team slug) |


### x gh team child

羅列指定團隊的子團隊


- **Usage**:

```sh
x gh team child <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 團隊名(team slug) |


### x gh team repo

管理組織團隊倉庫


- **Examples**:

列出對經過身份驗證的用户可見的團隊倉庫

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

將已有存儲庫 &lt;repo_1&gt; &lt;repo_2&gt; 添加到團隊

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | 列出對經過身份驗證的用户可見的團隊倉庫 |
| [x gh team repo check](#x-gh-team-repo-check) | 校驗團隊是否具有該repo的權限 |
| [x gh team repo add](#x-gh-team-repo-add) | 將已有存儲庫添加到團隊 |
| [x gh team repo edit](#x-gh-team-repo-edit) | 更新團隊對倉庫的權限 |
| [x gh team repo rm](#x-gh-team-repo-rm) | 從組織團隊中移除倉庫 |


### x gh team repo ls

列出對經過身份驗證的用户可見的團隊倉庫


- **Usage**:

```sh
x gh team repo ls
```

### x gh team repo check

校驗團隊是否具有該repo的權限


- **Usage**:

```sh
x gh team repo check <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名 |


### x gh team repo add

將已有存儲庫添加到團隊


- **Examples**:

將已有存儲庫 &lt;repo_1&gt; &lt;repo_2&gt; 添加到團隊

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Usage**:

```sh
x gh team repo add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名 |


### x gh team repo edit

更新團隊對倉庫的權限


- **Usage**:

```sh
x gh team repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名 |


### x gh team repo rm

從組織團隊中移除倉庫


- **Usage**:

```sh
x gh team repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名 |
