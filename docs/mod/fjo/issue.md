---
url: /mod/fjo/issue.md
---
# x fjo issue

倉庫 issue 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo issue ls](#x-fjo-issue-ls) | 列出倉庫 issue |
| [x fjo issue create](#x-fjo-issue-create) | 創建 issue |
| [x fjo issue edit](#x-fjo-issue-edit) | 編輯 issue |
| [x fjo issue close](#x-fjo-issue-close) | 關閉 issue |
| [x fjo issue reopen](#x-fjo-issue-reopen) | 重新打開 issue |


### x fjo issue ls

列出倉庫 issue


- **Examples**:

查看 x-cmd/x-cmd 倉庫中標籤是 bug, 並且已經關閉了的 issue

```sh
x fjo issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Usage**:

```sh
x fjo issue ls
```

### x fjo issue create

創建 issue


- **Examples**:

在 ollama/ollama 倉庫創建一個標題為 "A new bug" , 內容為 "it is a new bug" 的 issue

```sh
x fjo issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Usage**:

```sh
x fjo issue create
```

### x fjo issue edit

編輯 issue


- **Usage**:

```sh
x fjo issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | issue 狀態 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--title` &lt;string&gt; | 標題 |
| `--ref` &lt;base&gt; | 源分支名稱或 .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | issue的內容 |
| `--assignees` &lt;Array&gt; | 負責此拉取請求的用户 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--due_date` &lt;timestamp&gt; | 截止日期 |
| `--unset_due_date` | 不設定截止日期 |
| `--json`, `-j` | 以 JSON 格式輸出數據 |


### x fjo issue close

關閉 issue


- **Examples**:

關閉 id 為 20 的 issue

```sh
x fjo issue close -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x fjo issue close <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號 |


### x fjo issue reopen

重新打開 issue


- **Examples**:

重新打開 x-cmd/x-cmd 倉庫 id 為 20 的 issue

```sh
x fjo issue reopen -r x-cmd/x-cmd 20
```

- **Usage**:

```sh
x fjo issue reopen <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號 |
