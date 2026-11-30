---
url: /mod/gh/repo-pr.md
---
# x gh repo pr

倉庫 pull request 管理

## Examples

羅列出狀態為開啓的 pull request 列表

```sh
x gh repo pr ls --repo <owner/repo>
```

扁平化合並 &lt;pr_number&gt; pull request 於 &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | 羅列倉庫 pull requests |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | 合併 pull request |
| [x gh repo pr create](#x-gh-repo-pr-create) | 創建倉庫 pull request |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | 修改倉庫 pull request |
| [x gh repo pr info](#x-gh-repo-pr-info) | 輸出倉庫 pull request 信息 |


### x gh repo pr ls

羅列倉庫 pull requests


- **Examples**:

羅列出狀態為開啓的 pull request 列表

```sh
x gh repo pr ls --repo <owner/repo>
```

- **Usage**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

合併 pull request


- **Examples**:

扁平化合並 &lt;pr_number&gt; pull request 於 &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x gh repo pr merge <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


### x gh repo pr create

創建倉庫 pull request


- **Usage**:

```sh
x gh repo pr create
```

### x gh repo pr edit

修改倉庫 pull request


- **Usage**:

```sh
x gh repo pr edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


### x gh repo pr info

輸出倉庫 pull request 信息


- **Usage**:

```sh
x gh repo pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |
