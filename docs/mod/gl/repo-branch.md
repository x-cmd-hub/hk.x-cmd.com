---
url: /mod/gl/repo-branch.md
---
# x gl repo branch

倉庫分支管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | 列出倉庫分支 |
| [x gl repo branch info](#x-gl-repo-branch-info) | 獲取倉庫分支信息 |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | 刪除倉庫分支 |
| [x gl repo branch default](#x-gl-repo-branch-default) | 設置默認分支 |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | 保護分支管理 |


### x gl repo branch ls

列出倉庫分支


- **Usage**:

```sh
x gl repo branch ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--search` &lt;owner/repo&gt; | 返回包含搜索字符串的分支列表 |
| `--page` | 目標頁碼 |
| `--per_page` | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo branch info

獲取倉庫分支信息


- **Usage**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo branch rm

刪除倉庫分支


- **Usage**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--merged` | 刪除合併到倉庫默認分支中的所有分支 |


### x gl repo branch default

設置默認分支


- **Usage**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo branch protection

保護分支管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | 保護分支信息 |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | 保護分支列表 |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | 刪除分支保護 |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | 將分支設置為保護分支 |


### x gl repo branch protection info

保護分支信息


- **Usage**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo branch protection ls

保護分支列表


- **Usage**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--search` | 要搜索的受保護分支的名稱或部分名稱 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo branch protection unset

刪除分支保護


- **Usage**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |


### x gl repo branch protection set

將分支設置為保護分支


- **Usage**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--push_access_level` | 允許推送的訪問級別（默認值：40） |
| `--merge_access_level` | 允許合併的訪問級別（默認值：40） |
| `--unprotect_access_level` | 允許取消保護的訪問級別（默認值：40） |
| `--allow_force_push` | 允許所有具有推送訪問權限的用户強制推送 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
