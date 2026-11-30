---
url: /mod/gt/repo-hook.md
---
# x gt repo hook

倉庫鈎子管理

## Examples

為&lt;owner/repo&gt;倉庫設置默認推送鈎子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

僅設置&lt;owner/repo&gt;倉庫issue鈎子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | 羅列倉庫鈎子 |
| [x gt repo hook create](#x-gt-repo-hook-create) | 創建倉庫鈎子 |
| [x gt repo hook info](#x-gt-repo-hook-info) | 輸出倉庫鈎子信息 |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | 修改倉庫鈎子 |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | 刪除倉庫鈎子 |
| [x gt repo hook test](#x-gt-repo-hook-test) | 測試連接倉庫定義URL路徑 |


### x gt repo hook ls

羅列倉庫鈎子


- **Usage**:

```sh
x gt repo hook ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt repo hook create

創建倉庫鈎子


- **Examples**:

為&lt;owner/repo&gt;倉庫設置默認推送鈎子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

僅設置&lt;owner/repo&gt;倉庫issue鈎子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **Usage**:

```sh
x gt repo hook create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--url` &lt;url&gt; | 遠程HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 加密類型 |
| `--password` &lt;password&gt; | 請求URL攜帶密碼, 防止惡意請求 |
| `--no_push_events` | 關閉推送鈎子事件(默認設置為推送鈎子) |
| `--tag_push_events` | 開啓提交Tag到倉庫鈎子事件 |
| `--issues_events` | 開啓創建/關閉Issue鈎子事件 |
| `--note_events` | 開啓評論了Issue/代碼等鈎子事件 |
| `--merge_requests_events` | 開啓合併請求和合並後鈎子事件 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo hook info

輸出倉庫鈎子信息


- **Usage**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子ID (可通過 `x gt repo hook ls` 獲取) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo hook edit

修改倉庫鈎子


- **Usage**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子ID (可通過 `x gt repo hook ls` 獲取) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--url` &lt;url&gt; | 遠程HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 加密類型 |
| `--password` &lt;password&gt; | 請求URL攜帶密碼, 防止惡意請求 |
| `--no_push_events` | 關閉推送鈎子事件(默認設置為推送鈎子) |
| `--tag_push_events` | 開啓提交Tag到倉庫鈎子事件 |
| `--issues_events` | 開啓創建/關閉Issue鈎子事件 |
| `--note_events` | 開啓評論了Issue/代碼等鈎子事件 |
| `--merge_requests_events` | 開啓合併請求和合並後鈎子事件 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo hook rm

刪除倉庫鈎子


- **Usage**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子ID (可通過 `x gt repo hook ls` 獲取) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--yes`, `-y` | 忽略命令列刪除攔截提示 |


### x gt repo hook test

測試連接倉庫定義URL路徑


- **Usage**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子ID (可通過 `x gt repo hook ls` 獲取) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
