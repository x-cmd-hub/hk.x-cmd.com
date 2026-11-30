---
url: /mod/gh/repo-tag.md
---
# x gh repo tag

倉庫標籤管理

## Examples

為 GitHub 的 &lt;owner/repo&gt; 的遠程倉庫為 &lt;commit_sha&gt; 創建一個 v0.0.1 的標籤

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | 羅列倉庫標籤列表 |
| [x gh repo tag info](#x-gh-repo-tag-info) | 輸出倉庫標籤詳細信息 |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | 輸出 Git 資料庫的 tag 引用信息 |
| [x gh repo tag create](#x-gh-repo-tag-create) | 創建倉庫標籤 |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | 刪除倉庫標籤 |


### x gh repo tag ls

羅列倉庫標籤列表


- **Usage**:

```sh
x gh repo tag ls
```

### x gh repo tag info

輸出倉庫標籤詳細信息


- **Usage**:

```sh
x gh repo tag info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤名稱 e.g (v0.0.1) 或 .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

輸出 Git 資料庫的 tag 引用信息


- **Usage**:

```sh
x gh repo tag ref <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤名稱 e.g (v0.0.1) |


### x gh repo tag create

創建倉庫標籤



::: tip
`--object` 通常是以指定分支最新的 commit 進行創建標籤，而分支對應 &lt;commit_sha&gt; 你可以通過 `x gh repo branch ...` 的信息進行獲取
:::


- **Examples**:

為 GitHub 的 &lt;owner/repo&gt; 的遠程倉庫基於 &lt;commit_sha&gt; 創建一個 v0.0.1 的標籤

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **Usage**:

```sh
x gh repo tag create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤名稱 e.g (v0.0.1) |


### x gh repo tag rm

刪除倉庫標籤


- **Usage**:

```sh
x gh repo tag rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤名稱 e.g (v0.0.1) |
