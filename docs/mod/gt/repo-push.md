---
url: /mod/gt/repo-push.md
---
# x gt repo push

倉庫推送規則管理

## Examples

啓用並設置 &lt;owner/repo&gt; 倉庫推送郵箱後綴規則為 '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | 設置倉庫推送規則 |
| [x gt repo push info](#x-gt-repo-push-info) | 輸出倉庫推送規則信息 |


### x gt repo push set

設置倉庫推送規則


- **Examples**:

啓用並設置 &lt;owner/repo&gt; 倉庫推送郵箱後綴規則為 '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **Usage**:

```sh
x gt repo push set [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | 設置推送規則郵箱後綴 |
| `--commit_message_regex` &lt;regex&gt; | 設置推送 commit message 校驗正則 |
| `--max_file_size` &lt;size&gt; | 限制推送單文件體積(MB, &lt;=100MB) |
| `--restrict_push_own_commit` | 啓用只能推送自己的提交 |
| `--restrict_author_email_suffix` | 啓用只允許指定郵箱域名後綴的提交 |
| `--restrict_commit_message` | 啓用提交信息正則表達式校驗 |
| `--restrict_file_size` | 啓用限制單文件大小 |
| `--except_manager` | 啓用倉庫管理員不受上述規則限制 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo push info

輸出倉庫推送規則信息


- **Usage**:

```sh
x gt repo push info [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
