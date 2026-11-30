---
url: /mod/gh/issue.md
---
# x gh issue

倉庫 issue 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | 列出倉庫 issue |
| [x gh issue close](#x-gh-issue-close) | 關閉 issue |
| [x gh issue create](#x-gh-issue-create) | 創建 issue |
| [x gh issue edit](#x-gh-issue-edit) | 編輯 issue |
| [x gh issue reopen](#x-gh-issue-reopen) | 重新打開 issue |


### x gh issue ls

列出倉庫 issue


- **Examples**:

查看 x-cmd/x-cmd 倉庫中標籤是 bug, 並且已經關閉了的 issue

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gh issue ls
```

### x gh issue close

關閉 issue


- **Examples**:

關閉 id 為 20 的 issue

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x gh issue close <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號 |


### x gh issue create

創建 issue


- **Examples**:

在 x-cmd/x-cmd 倉庫創建一個標題為 "A new bug" , 內容為 "it is a new bug", 標籤為 bug 的 issue

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **Usage**:

```sh
x gh issue create
```

### x gh issue edit

編輯 issue


- **Usage**:

```sh
x gh issue edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號 |


### x gh issue reopen

重新打開 issue


- **Examples**:

重新打開 x-cmd/x-cmd 倉庫 id 為 20 的 issue

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x gh issue reopen <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號 |
