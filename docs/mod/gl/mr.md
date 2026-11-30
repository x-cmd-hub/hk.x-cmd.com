---
url: /mod/gl/mr.md
---
# x gl mr

`x gl repo mr` 的簡寫別名

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl mr ls](#x-gl-mr-ls) | 羅列項目合併請求 |
| [x gl mr create](#x-gl-mr-create) | 創建項目合併請求 |
| [x gl mr edit](#x-gl-mr-edit) | 更新項目合併請求 |
| [x gl mr merge](#x-gl-mr-merge) | 合併項目合併請求 |
| [x gl mr rm](#x-gl-mr-rm) | 刪除項目合併請求 |
| [x gl mr info](#x-gl-mr-info) | 獲取項目合併請求信息 |


### x gl mr ls

羅列項目合併請求


- **Usage**:

```sh
x gl mr ls
```

### x gl mr create

創建項目合併請求


- **Examples**:

在 &lt;owner/repo&gt; 項目中創建標題為 &lt;title&gt; 從 &lt;source_branch&gt; 分支到 &lt;target_branch&gt; 分支的合併請求

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Usage**:

```sh
x gl mr create
```

### x gl mr edit

更新項目合併請求


- **Examples**:

修改 &lt;owner/repo&gt; 項目中合併請求 id 為 16533 的標題

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Usage**:

```sh
x gl mr edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |


### x gl mr merge

合併項目合併請求


- **Examples**:

合併 &lt;owner/repo&gt; 項目中 id 為 16533 的合併請求

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl mr merge <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |


### x gl mr rm

刪除項目合併請求


- **Examples**:

刪除 &lt;owner/repo&gt; 項目中 id 為 16533 的合併請求

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl mr rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |


### x gl mr info

獲取項目合併請求信息


- **Examples**:

獲取 &lt;owner/repo&gt; 項目中 id 為 16533 的合併請求信息

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl mr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 合併請求 id |
