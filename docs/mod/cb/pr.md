---
url: /mod/cb/pr.md
---
# x cb pr

倉庫 pull request 管理

## Examples

羅列出狀態為開啓的 pull request 列表

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

在 x-cmd/x-cmd 倉庫創建一個標題為 "The bug is fixed" 的 pull request

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb pr ls](#x-cb-pr-ls) | 羅列倉庫 pull requests |
| [x cb pr create](#x-cb-pr-create) | 創建倉庫 pull request |
| [x cb pr edit](#x-cb-pr-edit) | 修改倉庫 pull request |
| [x cb pr info](#x-cb-pr-info) | 輸出倉庫 pull request 信息 |
| [x cb pr merge](#x-cb-pr-merge) | 合併 pull request |
| [x cb pr view](#x-cb-pr-view) | 使用瀏覽器打開 pull request |


### x cb pr ls

羅列倉庫 pull requests


- **Examples**:

羅列出狀態為開啓的 pull request 列表

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

- **Usage**:

```sh
x cb pr ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | 根據狀態過濾 pull request |
| `--sort` &lt;way&gt; |  | 排序方式 |
| `--labels` &lt;labels&gt; |  | issue 標籤 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--limit` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x cb pr create

創建倉庫 pull request


- **Examples**:

在 x-cmd/x-cmd 倉庫創建一個標題為 "The bug is fixed" 的 pull request

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Usage**:

```sh
x cb pr create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--title` &lt;title&gt; | pull request 標題 |
| `--head` &lt;branch&gt; | 源分支 |
| `--base` &lt;branch&gt; | 提交目標分支的名稱 |
| `--body` &lt;content&gt; | pull request 內容 |
| `--due_date` &lt;timestamp&gt; | 截止日期 |
| `--assignee` &lt;assignee&gt; | 負責此拉取請求的用户 |
| `--assignees` &lt;array&gt; | 負責此拉取請求的用户 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;labels&gt; | 標籤 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x cb pr edit

修改倉庫 pull request


- **Usage**:

```sh
x cb pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | pull request 狀態 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--title` &lt;title&gt; | pull request 標題 |
| `--base` &lt;branch&gt; | 提交目標分支的名稱 |
| `--body` &lt;content&gt; | pull request 內容 |
| `--due_date` &lt;timestamp&gt; | 截止日期 |
| `--unset_due_date` | 不設定截止日期 |
| `--assignee` &lt;assignee&gt; | 負責此拉取請求的用户 |
| `--assignees` &lt;array&gt; | 負責此拉取請求的用户 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;labels&gt; | 標籤 |
| `--allow_maintainer_edit` | 允許維護者編輯 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x cb pr info

輸出倉庫 pull request 信息


- **Usage**:

```sh
x cb pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


### x cb pr merge

合併 pull request


- **Examples**:

扁平化合並 &lt;pr_number&gt; pull request 於 &lt;owner/repo&gt;

```sh
x cb repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x cb pr merge [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | 合併的方式 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--MergeCommitID` &lt;string&gt; | 合併提交ID |
| `--MergeMessageField` &lt;string&gt; | 合併消息字段 |
| `--MergeTitleField` &lt;string&gt; | 合併標題字段 |
| `--head_commit_id` &lt;string&gt; | 提交頭 ID |
| `--force_merge` | 強制合併 |
| `--delete_branch_after_merge` | 合併後刪除分支 |
| `--merge_when_checks_succeed` | 檢查成功時合併 |


### x cb pr view

使用瀏覽器打開 pull request


- **Usage**:

```sh
x cb pr view <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |
