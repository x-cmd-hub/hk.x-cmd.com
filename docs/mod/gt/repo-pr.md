---
url: /mod/gt/repo-pr.md
---
# x gt repo pr

倉庫 pull request 管理

## Examples

羅列出狀態為開啓的 pull request 列表

```sh
x gt repo pr ls --repo <owner/repo>
```

審查通過, 測試通過, 扁平化合並 &lt;pr_number&gt; pull request 於 &lt;owner/repo&gt;

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | 設置倉庫 pull request 的審查員和測試員的配置 |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | 羅列倉庫 pull requests |
| [x gt repo pr create](#x-gt-repo-pr-create) | 創建倉庫 pull request |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | 修改倉庫 pull request |
| [x gt repo pr info](#x-gt-repo-pr-info) | 輸出倉庫 pull request 信息 |
| [x gt repo pr log](#x-gt-repo-pr-log) | 羅列 pull request 日誌 |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | 羅列 pull request 提交信息 |
| [x gt repo pr web](#x-gt-repo-pr-web) | 開啓 pull request 在瀏覽器 |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | 合併 pull request |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | pull request 審查管理 |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | pull request 測試管理 |


### x gt repo pr set

設置倉庫 pull request 的審查員和測試員的配置


- **Examples**:

設置 x-foo 和 x-bar 作為 &lt;owner/repo&gt; 倉庫的審查員和測試員

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Usage**:

```sh
x gt repo pr set [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 審查員用户名列表 |
| `--testers` &lt;userlist(separator ,)&gt; | 測試員用户名列表 |
| `--assignees_number` &lt;num&gt; | 審查員數量 |
| `--testers_number` &lt;num&gt; | 測試員數量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr ls

羅列倉庫 pull requests


- **Usage**:

```sh
x gt repo pr ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--state` &lt;open,merged,closed,all&gt; | pull request 狀態 |
| `--head` &lt;branch&gt; | 源分支 |
| `--base` &lt;branch&gt; | 提交目標分支的名稱 |
| `--since` &lt;ISO 8601&gt; | 起始的更新時間 |
| `--sort` &lt;created,updated...&gt; | 排序方式 |
| `--direction` &lt;desc,asc&gt; | 排序方向 |
| `--milestone_number` &lt;id&gt; | 里程碑序號(id) |
| `--labels` &lt;labels(separator ,)&gt; | 標籤過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr create

創建倉庫 pull request


- **Usage**:

```sh
x gt repo pr create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--title` &lt;title&gt; | pull request 標題 |
| `--head` &lt;branch&gt; | 源分支 |
| `--base` &lt;branch&gt; | 提交目標分支的名稱 |
| `--body` &lt;content&gt; | pull request 內容 |
| `--milestone_number` &lt;id&gt; | 里程碑序號(id) |
| `--labels` &lt;labels(separator ,)&gt; | 標籤 |
| `--issue` &lt;issue_id&gt; | 關聯 issue 編號 |
| `--assignees` &lt;userlist(separator ,)&gt; | 審查員用户名列表 |
| `--testers` &lt;userlist(separator ,)&gt; | 測試員用户名列表 |
| `--assignees_number` &lt;num&gt; | 審查員數量 |
| `--testers_number` &lt;num&gt; | 測試員數量 |
| `--close_related_issue` | 合併PR後關閉關聯issue |
| `--prune_source_branch` | 合併PR後是否刪除源分支 |
| `--draft` | 設置為草稿 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr edit

修改倉庫 pull request


- **Usage**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--state` &lt;open,closed&gt; | pull request 狀態 |
| `--title` &lt;title&gt; | pull request 標題 |
| `--body` &lt;content&gt; | pull request 內容 |
| `--milestone_number` &lt;id&gt; | 里程碑序號(id) |
| `--labels` &lt;labels(separator ,)&gt; | 標籤 |
| `--assignees_number` &lt;num&gt; | 審查員數量 |
| `--testers_number` &lt;num&gt; | 測試員數量 |
| `--draft` | 設置為草稿 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr info

輸出倉庫 pull request 信息


- **Usage**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr log

羅列 pull request 日誌


- **Usage**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--sort` &lt;desc,asc...&gt; | 排序方式 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr commit

羅列 pull request 提交信息


- **Usage**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt repo pr web

開啓 pull request 在瀏覽器


- **Usage**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gt repo pr merge

合併 pull request


- **Usage**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | 合併方式 |
| `--title` &lt;merge_title&gt; | 合併標題 |
| `--description` &lt;desc&gt; | 合併描述 |
| `--prune_source_branch` | 刪除源分支 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr assign

pull request 審查管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | 添加審查員 |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | 移除審查員 |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | 重置審查員 |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | 處理審核通過 |


### x gt repo pr assign add

添加審查員


- **Usage**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 審查員用户名列表 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr assign rm

移除審查員


- **Usage**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 審查員用户名列表 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr assign reset

重置審查員


- **Usage**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--reset_all` | 重置所有 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr assign review

處理審核通過


- **Usage**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--force` | 強制 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr tester

pull request 測試管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | 添加測試員 |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | 移除測試員 |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | 重置測試員 |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | 處理測試通過 |


### x gt repo pr tester add

添加測試員


- **Usage**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | 測試員用户名列表 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr tester rm

移除測試員


- **Usage**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | 測試員用户名列表 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr tester reset

重置測試員


- **Usage**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--reset_all` | 重置所有 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo pr tester test

處理測試通過


- **Usage**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--force` | 強制 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
