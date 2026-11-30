---
url: /mod/gt/issue.md
---
# x gt issue

Issue 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | 羅列 issue |
| [x gt issue info](#x-gt-issue-info) | 獲取 issue 詳細信息 |
| [x gt issue create](#x-gt-issue-create) | 創建 issue |
| [x gt issue edit](#x-gt-issue-edit) | 編輯 issue |


### x gt issue ls

羅列 用户&#124;倉庫&#124;企業 issue



`x gt issue ls` 是一個多命令複合命令, 旨在方便快速使用
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

如果你需要更多控制指令或者編寫腳本, 請使用他們


- **Examples**:

羅列當前用户的 issues

```sh
x gt issue ls
```

羅列 &lt;owner/repo&gt; 倉庫 issues

```sh
x gt issue ls <owner/repo>
```

羅列 &lt;enterprise_address&gt; 企業 issues

```sh
x gt issue ls <enterprise_address>
```

- **Usage**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 所屬空間地址(企業&#124;倉庫 owner/repo)[可選: 使用當前用户] |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | 排序方向 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 狀態 |
| `--labels` &lt;label(separator ,)&gt; | 標籤過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt issue info

獲取 issue 詳細信息



`x gt issue info` 是一個多命令複合命令, 旨在方便快速使用
* `x gt repo issue info`
* `x gt enterprise issue info`

如果你需要更多控制指令或者編寫腳本, 請使用他們


- **Examples**:

獲取輸出 &lt;owner&gt;/&lt;repo&gt; 倉庫的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

獲取輸出 &lt;owner&gt;/&lt;repo&gt; 倉庫的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

獲取輸出 &lt;enterprise_address&gt; 企業的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

獲取輸出 &lt;enterprise_address&gt; 企業的 &lt;issue_number&gt; issue 信息

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **Usage**:

```sh
x gt issue info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


### x gt issue create

創建 issue


- **Usage**:

```sh
x gt issue create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owner` &lt;path&gt; | 所屬空間地址 (企業名ownerPath/RepoPath) |
| `--title` &lt;title&gt; | issue 標題 |
| `--body` &lt;str&gt; | issue 內容 (支持 markdown) |
| `--type` &lt;issue_type&gt; | 自定義 issue 類型(非企業默認 issue 類型為“任務”) |
| `--assignee` &lt;user_login&gt; | issue 負責人 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue 協助者 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;label(separator ,)&gt; | 標籤名 |
| `--program` &lt;id&gt; | 項目 ID |
| `--security` | 標記為私有 issue |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt issue edit

編輯 issue


- **Examples**:

變更 &lt;enterprise_address&gt; 企業的 &lt;issue_number&gt; issue 狀態為進行中

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **Usage**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owner` &lt;path&gt; | 所屬空間地址 (企業名ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | issue 狀態 |
| `--title` &lt;title&gt; | issue 標題 |
| `--body` &lt;str&gt; | issue 內容 (支持 markdown) |
| `--type` &lt;issue_type&gt; | 自定義 issue 類型(非企業默認 issue 類型為“任務”) |
| `--assignee` &lt;user_login&gt; | issue 負責人 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue 協助者 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--labels` &lt;label(separator ,)&gt; | 標籤名 |
| `--program` &lt;id&gt; | 項目 ID |
| `--security` | 標記為私有 issue |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
