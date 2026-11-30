---
url: /mod/gl/repo-member.md
---
# x gl repo member

倉庫成員管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | 列出倉庫成員 |
| [x gl repo member info](#x-gl-repo-member-info) | 顯示倉庫成員用户信息 |
| [x gl repo member add](#x-gl-repo-member-add) | 添加倉庫成員 |
| [x gl repo member edit](#x-gl-repo-member-edit) | 更新倉庫成員 |
| [x gl repo member rm](#x-gl-repo-member-rm) | 刪除倉庫成員 |


### x gl repo member ls

列出倉庫成員


- **Usage**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--query` | 搜索特定用户 |
| `--skip_users` | 篩選出具有指定 ID 的用户 |
| `--show_seat_info` | 顯示用户的座位信息 |
| `--page` | 目標頁碼 |
| `--per_page` | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo member info

顯示倉庫成員用户信息


- **Usage**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;用户地址&gt; 或 .id=&lt;用户_id&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo member add

添加倉庫成員


- **Examples**:

為 &lt;owner/repo&gt; 項目添加 &lt;user_path&gt; 用户為項目成員, 並賦予 developer(30) 權限等級

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **Usage**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;用户ID&gt; |
| `#n` |  |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 項目權限等級設置 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--expires_at` | 格式為“年-月-日”的日期字符串 |
| `--invite_source` | 啓動成員創建過程的邀請源 |
| `--tasks_to_be_done` | 邀請者希望成員關注的任務 |
| `--tasks_repo_id` | 用於在其中創建任務事務的項目 ID |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo member edit

更新倉庫成員


- **Usage**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;用户ID&gt; |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 項目權限等級設置 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--expires_at` | 格式為“年-月-日”的日期字符串 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo member rm

刪除倉庫成員


- **Usage**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;用户ID&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--unassign_issuables` | 取消分配可頒發對象 |
| `--yes`, `-y` | 忽略刪除提示攔截 |
