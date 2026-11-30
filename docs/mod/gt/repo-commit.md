---
url: /mod/gt/repo-commit.md
---
# x gt repo commit

倉庫提交管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | 羅列倉庫提交信息 |
| [x gt repo commit info](#x-gt-repo-commit-info) | 輸出倉庫提交詳細信息 |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | 顯示兩者提交的差異信息 |


### x gt repo commit ls

羅列倉庫提交信息


- **Usage**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名或commit SHA |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `-p`, `--path` &lt;filer_path&gt; | 過濾倉庫文件路徑 |
| `--author` &lt;user&#124;email&gt; | 過濾提交用户名或郵箱 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo commit info

輸出倉庫提交詳細信息


- **Usage**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名或commit SHA |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo commit diff

顯示兩者提交的差異信息


- **Usage**:

```sh
x gt repo commit diff [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | 基於分支名或commit SHA |
| `--head` &lt;branch&#124;commit SHA&gt; | 目標分支名或commit SHA |
