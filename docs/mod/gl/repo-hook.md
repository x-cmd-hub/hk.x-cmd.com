---
url: /mod/gl/repo-hook.md
---
# x gl repo hook

倉庫鈎子管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | 羅列倉庫鈎子 |
| [x gl repo hook info](#x-gl-repo-hook-info) | 輸出倉庫鈎子信息 |
| [x gl repo hook create](#x-gl-repo-hook-create) | 創建倉庫鈎子 |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | 修改倉庫鈎子 |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | 刪除倉庫鈎子 |


### x gl repo hook ls

羅列倉庫鈎子


- **Usage**:

```sh
x gl repo hook ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo hook info

輸出倉庫鈎子信息


- **Examples**:

獲取 &lt;owner/repo&gt; 項目中 id 為 16533 的 hook 信息

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鈎子的唯一標識符 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo hook create

創建倉庫鈎子


- **Examples**:

為 &lt;owner/repo&gt; 項目添加一個鏈接為 &lt;url&gt; 的 hook

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **Usage**:

```sh
x gl repo hook create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--url` | hook 的鏈接 |
| `--token` | 用於驗證接收到的有效載荷的密鑰令牌 |
| `--push_events_branch_filter` | 僅對匹配分支的推送事件觸發 hook |
| `--issues_events` | 在 issue 事件上觸發 hook |
| `--job_events` | 在作業事件上觸發 hook |
| `--note_events` | 在筆記事件上觸發 hook |
| `--push_events` | 在推送事件上觸發 hook |
| `--pipeline_events` | 在管道事件上觸發 hook |
| `--tag_push_events` | 在標籤推送事件上觸發 hook |
| `--wiki_page_events` | 在 wiki 事件上觸發 hook |
| `--deployment_events` | 在部署事件上觸發 hook |
| `--merge_requests_events` | 在合併請求事件上觸發 hook |
| `--enable_ssl_verification` | 觸發 hook 時進行 SSL 驗證 |
| `--confidential_note_events` | 在機密筆記事件上觸發 hook |
| `--confidential_issues_events` | 在機密問題事件上觸發 hook |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo hook edit

修改倉庫鈎子


- **Examples**:

修改 &lt;owner/repo&gt; 項目中 hook id 為 16533 的 url

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **Usage**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鈎子的唯一標識符 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--url` | hook 的鏈接 |
| `--token` | 用於驗證接收到的有效載荷的密鑰令牌 |
| `--push_events_branch_filter` | 僅對匹配分支的推送事件觸發 hook |
| `--issues_events` | 在問題事件上觸發 hook |
| `--job_events` | 在作業事件上觸發 hook |
| `--note_events` | 在筆記事件上觸發 hook |
| `--push_events` | 在推送事件上觸發 hook |
| `--pipeline_events` | 在管道事件上觸發 hook |
| `--releases_events` | 在發佈事件上觸發 hook |
| `--tag_push_events` | 在標籤推送事件上觸發 hook |
| `--wiki_events` | 在 wiki 事件上觸發 hook |
| `--deployment_events` | 在部署事件上觸發 hook |
| `--merge_requests_events` | 在合併請求事件上觸發 hook |
| `--enable_ssl_verification` | 觸發 hook 時進行 SSL 驗證 |
| `--confidential_note_events` | 在機密筆記事件上觸發 hook |
| `--confidential_issues_events` | 在機密問題事件上觸發 hook |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo hook rm

刪除倉庫鈎子


- **Examples**:

刪除 &lt;owner/repo&gt; 項目中 id 為 16533 的 hook

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鈎子的唯一標識符 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--yes`, `-y` | 忽略刪除提示攔截 |
