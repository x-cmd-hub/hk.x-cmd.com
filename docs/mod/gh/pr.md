---
url: /mod/gh/pr.md
---
# x gh pr

倉庫 pull request 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | 羅列倉庫 pull requests |
| [x gh pr merge](#x-gh-pr-merge) | 合併 pull request |
| [x gh pr create](#x-gh-pr-create) | 創建倉庫 pull request |
| [x gh pr edit](#x-gh-pr-edit) | 修改倉庫 pull request |
| [x gh pr info](#x-gh-pr-info) | 輸出倉庫 pull request 信息 |


### x gh pr ls

羅列倉庫 pull requests


- **Examples**:

羅列 ollama/ollama 倉庫狀態為開啓的 pull request 列表

```sh
x gh pr ls --repo ollama/ollama
```

羅列 ollama/ollama 倉庫狀態為關閉的 pull request 列表

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **Usage**:

```sh
x gh pr ls
```

### x gh pr merge

合併 pull request


- **Examples**:

扁平化合並 x-cmd/x-cmd 倉庫 PR ID 為 1 的 pull request

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **Usage**:

```sh
x gh pr merge <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


### x gh pr create

創建倉庫 pull request


- **Examples**:

在 x-cmd-pkg/x-cmd-pkg 倉庫新建一個 PR, 標題是 "fix bug", 描述內容是 "fix a bug", 源分支是 my_branch , 目標分支是 main

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **Usage**:

```sh
x gh pr create
```

### x gh pr edit

修改倉庫 pull request


- **Examples**:

把 PR 序號為 1 的 PR 的標題改為 "fix bug"

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **Usage**:

```sh
x gh pr edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


### x gh pr info

輸出倉庫 pull request 信息


- **Examples**:

查看 ollama/ollama 倉庫 PR 序號為 1 的 PR

```sh
x gh pr info --repo ollama/ollama 1
```

- **Usage**:

```sh
x gh pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |
