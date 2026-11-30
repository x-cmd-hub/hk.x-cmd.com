---
url: /mod/gt/repo-issue.md
---
# x gt repo issue

倉庫 issue 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | 羅列倉庫所有 issue |
| [x gt repo issue info](#x-gt-repo-issue-info) | 輸出倉庫 issue 詳細信息 |
| [x gt repo issue log](#x-gt-repo-issue-log) | 羅列倉庫 issue 的日誌 |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | issue 評論管理 |


### x gt repo issue ls

羅列倉庫所有 issue


- **Usage**:

```sh
x gt repo issue ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--direction` &lt;desc,asc&gt; | 排序方向 |
| `--sort` &lt;created,updated&gt; | 排序方式 |
| `--state` &lt;all,...&gt; | issue 狀態 |
| `--labels` &lt;labels(separator ,)&gt; | 標籤過濾 |
| `--assignee` &lt;username&gt; | 負責人 |
| `--creator` &lt;username&gt; | 創建者 |
| `--program` &lt;project_name&gt; | 所屬項目名稱 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo issue info

輸出倉庫 issue 詳細信息


- **Usage**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo issue log

羅列倉庫 issue 的日誌


- **Usage**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--sort` &lt;desc,asc&gt; | 排序方向 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo issue comment

issue 評論管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | 羅列 issue 評論 |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | 創建 issue 評論 |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | 修改 issue 評論 |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | 刪除 issue 評論 |


### x gt repo issue comment ls

羅列 issue 評論


- **Usage**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--since` &lt;ISO 8601&gt; | 返回自該時間之後數據 |
| `--order` &lt;asc,desc&gt; | 排序方向 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo issue comment create

創建 issue 評論


- **Usage**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--body` &lt;body&gt; | 評論內容 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo issue comment edit

修改 issue 評論


- **Usage**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--body` &lt;body&gt; | 評論內容 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo issue comment rm

刪除 issue 評論


- **Usage**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
