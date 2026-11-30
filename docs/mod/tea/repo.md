---
url: /mod/tea/repo.md
---
# x tea repo

倉庫管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | 交互式表格顯示所屬地址倉庫 |
| [x tea repo ll](#x-tea-repo-ll) | 終端表格顯示所屬地址倉庫 |
| [x tea repo info](#x-tea-repo-info) | 輸出信息 |
| [x tea repo cl](#x-tea-repo-cl) | 克隆倉庫 |
| [x tea repo create](#x-tea-repo-create) | 創建倉庫 |
| [x tea repo edit](#x-tea-repo-edit) | 修改倉庫信息 |
| [x tea repo tag](#x-tea-repo-tag) | 羅列倉庫標籤列表 |
| [x tea repo team](#x-tea-repo-team) | 羅列倉庫團隊列表 |
| [x tea repo rm](#x-tea-repo-rm) | 刪除倉庫 |
| [x tea repo collaborator](#x-tea-repo-collaborator) | 倉庫成員管理 |
| [x tea repo branch](#x-tea-repo-branch) | 倉庫分支管理 |
| [x tea repo pr](#x-tea-repo-pr) | 倉庫 pull request 管理 |
| [x tea repo hook](#x-tea-repo-hook) | 倉庫鈎子管理 |
| [x tea repo release](#x-tea-repo-release) | 倉庫發佈管理 |


### x tea repo ls

交互式表格顯示所屬地址倉庫



`x tea repo ls` 是一個多命令複合命令, 旨在方便快速使用
* `x tea user repo ls`
* `x tea org repo ls`



如果你需要更多控制指令, 請使用他們


- **Examples**:

羅列輸出當前用户倉庫

```sh
x tea repo ls
```

使用交互式 UI, 列出組織的倉庫

```sh
x tea repo ls <org_path>
```

- **Usage**:

```sh
x tea repo ls
```

### x tea repo ll

終端表格顯示所屬地址倉庫


- **Usage**:

```sh
x tea repo ll
```

### x tea repo info

輸出信息


- **Usage**:

```sh
x tea repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x tea repo cl

克隆倉庫


- **Usage**:

```sh
x tea repo cl|clone <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

創建倉庫



`x tea repo create` 是一個多命令複合命令, 旨在方便快速使用
* `x tea user repo create`
* `x tea org repo create`

如果你需要更多控制指令或者編寫腳本, 請使用他們


- **Examples**:

創建一個叫 x-cmd 的公開倉庫

```sh
x tea repo create --access public x-cmd
```

- **Usage**:

```sh
x tea repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x tea repo edit

修改倉庫信息


- **Examples**:

把 x-cmd 倉庫改為私人倉庫

```sh
x tea repo edit --access private user/x-cmd
```

把 x-cmd 倉庫重命名為 myrepo

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **Usage**:

```sh
x tea repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x tea repo tag

羅列倉庫標籤列表


- **Usage**:

```sh
x tea repo tag
```

### x tea repo team

羅列倉庫團隊列表


- **Usage**:

```sh
x tea repo team
```

### x tea repo rm

刪除倉庫


- **Usage**:

```sh
x tea repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x tea repo collaborator

倉庫成員管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | 交互式表格羅列倉庫成員 |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | 終端表格羅列倉庫成員 |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | 添加倉庫成員 |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | 修改倉庫成員權限 |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | 移除倉庫成員 |


### x tea repo collaborator ls

交互式表格羅列倉庫成員


- **Examples**:

以交互式 UI 格式羅列倉庫 &lt;owner&gt;/&lt;repo&gt; 的成員

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **Usage**:

```sh
x tea repo collaborator|c ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--limit` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x tea repo collaborator ll

終端表格羅列倉庫成員


- **Examples**:

終端表格羅列倉庫 &lt;owner&gt;/&lt;repo&gt; 的成員

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **Usage**:

```sh
x tea repo collaborator|c ll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--limit` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x tea repo collaborator add

添加倉庫成員


- **Examples**:

添加 &lt;user&gt; 成員到 &lt;org&gt;/&lt;repo&gt; 之中. 並賦予推送 &lt;push&gt; 權限

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |
| `#n` |  |


### x tea repo collaborator edit

修改倉庫成員權限


- **Usage**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x tea repo collaborator rm

移除倉庫成員


- **Usage**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |
| `#n` |  |


### x tea repo branch

倉庫分支管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | 交互式表格顯示倉庫分支 |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | 終端表格顯示倉庫分支 |
| [x tea repo branch info](#x-tea-repo-branch-info) | 輸出倉庫分支詳細信息 |
| [x tea repo branch create](#x-tea-repo-branch-create) | 創建倉庫分支 |
| [x tea repo branch default](#x-tea-repo-branch-default) | 設置倉庫默認分支 |


### x tea repo branch ls

交互式表格顯示倉庫分支


- **Examples**:

用交互式 UI, 列出 x-cmd/x-cmd 倉庫所有的分支

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

終端表格顯示倉庫分支


- **Examples**:

用終端表格, 列出 x-cmd/x-cmd 倉庫所有的分支

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **Usage**:

```sh
x tea repo branch ll
```

### x tea repo branch info

輸出倉庫分支詳細信息


- **Examples**:

列出 x-cmd/x-cmd 倉庫 main 分支的詳細信息

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **Usage**:

```sh
x tea repo branch info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x tea repo branch create

創建倉庫分支


- **Usage**:

```sh
x tea repo branch create
```

### x tea repo branch default

設置倉庫默認分支


- **Usage**:

```sh
x tea repo branch default <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x tea repo pr

倉庫 pull request 管理


- **Examples**:

羅列出狀態為開啓的 pull request 列表

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

在 x-cmd/x-cmd 倉庫創建一個標題為 "The bug is fixed" 的 pull request

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | 羅列倉庫 pull requests |
| [x tea repo pr create](#x-tea-repo-pr-create) | 創建倉庫 pull request |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | 修改倉庫 pull request |
| [x tea repo pr info](#x-tea-repo-pr-info) | 輸出倉庫 pull request 信息 |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | 合併 pull request |
| [x tea repo pr view](#x-tea-repo-pr-view) | 使用瀏覽器打開 pull request |


### x tea repo pr ls

羅列倉庫 pull requests


- **Examples**:

羅列出狀態為開啓的 pull request 列表

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Usage**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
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


### x tea repo pr create

創建倉庫 pull request


- **Examples**:

在 x-cmd/x-cmd 倉庫創建一個標題為 "The bug is fixed" 的 pull request

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Usage**:

```sh
x tea repo pr create [FLAGS]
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


### x tea repo pr edit

修改倉庫 pull request


- **Usage**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr info

輸出倉庫 pull request 信息


- **Usage**:

```sh
x tea repo pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


### x tea repo pr merge

合併 pull request


- **Examples**:

扁平化合並 &lt;pr_number&gt; pull request 於 &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr view

使用瀏覽器打開 pull request


- **Usage**:

```sh
x tea repo pr view <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR 序號 |


### x tea repo hook

倉庫鈎子管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | 羅列倉庫鈎子 |
| [x tea repo hook create](#x-tea-repo-hook-create) | 創建倉庫鈎子 |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | 修改倉庫鈎子 |
| [x tea repo hook info](#x-tea-repo-hook-info) | 輸出倉庫鈎子信息 |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | 刪除倉庫鈎子 |


### x tea repo hook ls

羅列倉庫鈎子


- **Usage**:

```sh
x tea repo hook ls
```

### x tea repo hook create

創建倉庫鈎子


- **Usage**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | 請求參考傳遞類型 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--url` &lt;url&gt; | 鈎子觸發的遠程 URL |
| `--type` &lt;type&gt; | 鈎子的類型 |
| `--events` &lt;events(separator ,)&gt; | 觸發鈎子的事件 |
| `--branch_filter` &lt;string&gt; | 分支過濾 |
| `--authorization_header` &lt;string&gt; | 授權標頭 |
| `--active` | 在觸發 Webhook 時發送通知 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x tea repo hook edit

修改倉庫鈎子


- **Usage**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子 ID |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | 請求參考傳遞類型 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--url` &lt;url&gt; | 鈎子觸發的遠程 URL |
| `--events` &lt;events(separator ,)&gt; | 觸發鈎子的事件 |
| `--branch_filter` &lt;string&gt; | 分支過濾 |
| `--authorization_header` &lt;string&gt; | 授權標頭 |
| `--active` | 在觸發 Webhook 時發送通知 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x tea repo hook info

輸出倉庫鈎子信息


- **Usage**:

```sh
x tea repo hook info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子 ID |


### x tea repo hook rm

刪除倉庫鈎子


- **Usage**:

```sh
x tea repo hook rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子 ID |


### x tea repo release

倉庫發佈管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | 羅列倉庫所有發行版本 |
| [x tea repo release create](#x-tea-repo-release-create) | 創建倉庫發行版本 |
| [x tea repo release rm](#x-tea-repo-release-rm) | 刪除倉庫發行版本 |
| [x tea repo release edit](#x-tea-repo-release-edit) | 編輯倉庫發行版本信息 |
| [x tea repo release info](#x-tea-repo-release-info) | 查看倉庫發行版本信息 |
| [x tea repo release latest](#x-tea-repo-release-latest) | 獲取倉庫最新的發行版本 |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | 倉庫發行附件資源管理 |


### x tea repo release ls

羅列倉庫所有發行版本


- **Examples**:

列出 x-cmd/x-cmd 所有的發佈版本

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x tea repo release ls
```

### x tea repo release create

創建倉庫發行版本


- **Usage**:

```sh
x tea repo release create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--tag` &lt;tag_name&gt; | 目標標籤名稱 |
| `--name` &lt;release_name&gt; | 發行名稱 |
| `--body` &lt;release_desc&gt; | 發行描述 |
| `--target_commitish` &lt;target_commitish&gt; | 發行的分支 |
| `--draft` | 是否為草稿 |
| `--prerelease` | 是否為預發版本 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x tea repo release rm

刪除倉庫發行版本


- **Usage**:

```sh
x tea repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發佈 ID |


### x tea repo release edit

編輯倉庫發行版本信息


- **Usage**:

```sh
x tea repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發佈 ID |


### x tea repo release info

查看倉庫發行版本信息


- **Usage**:

```sh
x tea repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發佈 ID |


### x tea repo release latest

獲取倉庫最新的發行版本


- **Usage**:

```sh
x tea repo release latest
```

### x tea repo release attachment

倉庫發行附件資源管理


- **Examples**:

羅列 &lt;owner/repo&gt; 倉庫中 &lt;releaese_id&gt; 發行版本中的所有附件資源

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

上傳 &lt;file_path&gt; 文件作為 &lt;owner/repo&gt; 倉庫中 &lt;releaese_id&gt; 發行版本的附件資源

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | 羅列倉庫附件資源 |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | 獲取倉庫附件資源詳細信息 |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | 上傳倉庫附件資源 |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | 修改倉庫附件資源信息 |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | 刪除倉庫附件資源 |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | 下載指定的倉庫附件資源 |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | 下載指定版本的所有附件資源 |


### x tea repo release attachment ls

羅列倉庫附件資源


- **Usage**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

獲取倉庫附件資源詳細信息


- **Usage**:

```sh
x tea repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID |


### x tea repo release attachment upload

上傳倉庫附件資源


- **Usage**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標上傳附件資源文件目錄地址, stdin '-' |


### x tea repo release attachment edit

修改倉庫附件資源信息


- **Usage**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID |


### x tea repo release attachment rm

刪除倉庫附件資源


- **Usage**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID |


### x tea repo release attachment download

下載指定的倉庫附件資源


- **Usage**:

```sh
x tea repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID |


### x tea repo release attachment downloadall

下載指定版本的所有附件資源


- **Usage**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發佈 ID |
