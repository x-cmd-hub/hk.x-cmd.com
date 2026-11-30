---
url: /mod/gt/repo-tag.md
---
# x gt repo tag

倉庫標籤管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | 羅列倉庫標籤 |
| [x gt repo tag create](#x-gt-repo-tag-create) | 創建倉庫標籤 |


### x gt repo tag ls

羅列倉庫標籤


- **Usage**:

```sh
x gt repo tag ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt repo tag create

創建倉庫標籤


- **Usage**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 新創建的標籤名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | 目標起始分支名 |
| `--message` &lt;tag_msg&gt; | 標籤信息 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
