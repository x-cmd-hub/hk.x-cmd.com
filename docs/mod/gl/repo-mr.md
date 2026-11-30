---
url: /mod/gl/repo-mr.md
---
# x gl repo mr

項目合併請求管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo mr ls](#x-gl-repo-mr-ls) | 羅列項目合併請求 |
| [x gl repo mr create](#x-gl-repo-mr-create) | 創建項目合併請求 |
| [x gl repo mr edit](#x-gl-repo-mr-edit) | 更新項目合併請求 |
| [x gl repo mr merge](#x-gl-repo-mr-merge) | 合併項目合併請求 |
| [x gl repo mr rm](#x-gl-repo-mr-rm) | 刪除項目合併請求 |
| [x gl repo mr info](#x-gl-repo-mr-info) | 獲取項目合併請求信息 |


### x gl repo mr ls

羅列項目合併請求


- **Usage**:

```sh
x gl repo mr|pr ls
```

### x gl repo mr create

創建項目合併請求


- **Examples**:

在 &lt;owner/repo&gt; 項目中創建標題為 &lt;title&gt; 從 &lt;source_branch&gt; 分支到 &lt;target_branch&gt; 分支的合併請求

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Usage**:

```sh
x gl repo mr|pr create
```

### x gl repo mr edit

更新項目合併請求


- **Examples**:

修改 &lt;owner/repo&gt; 項目中合併請求 id 為 16533 的標題

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Usage**:

```sh
x gl repo mr|pr edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |


### x gl repo mr merge

合併項目合併請求


- **Examples**:

合併 &lt;owner/repo&gt; 項目中 id 為 16533 的合併請求

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo mr|pr merge <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |


### x gl repo mr rm

刪除項目合併請求


- **Examples**:

刪除 &lt;owner/repo&gt; 項目中 id 為 16533 的合併請求

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo mr|pr rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |


### x gl repo mr info

獲取項目合併請求信息


- **Examples**:

獲取 &lt;owner/repo&gt; 項目中 id 為 16533 的合併請求信息

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo mr|pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |
