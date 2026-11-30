---
url: /mod/gt/repo-branch.md
---
# x gt repo branch

倉庫分支管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | 羅列倉庫分支列表 |
| [x gt repo branch info](#x-gt-repo-branch-info) | 輸出倉庫分支詳細信息 |
| [x gt repo branch create](#x-gt-repo-branch-create) | 創建倉庫分支 |
| [x gt repo branch default](#x-gt-repo-branch-default) | 設置倉庫默認分支 |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | 倉庫保護分支管理 |


### x gt repo branch ls

羅列倉庫分支列表


- **Usage**:

```sh
x gt repo branch ls [FLAGS]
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


### x gt repo branch info

輸出倉庫分支詳細信息


- **Usage**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo branch create

創建倉庫分支


- **Usage**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--refs` &lt;branch&gt; | 起點分支名 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo branch default

設置倉庫默認分支


- **Usage**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo branch protection

倉庫保護分支管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | 設置倉庫保護分支策略 |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | 修改倉庫保護分支策略 |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | 移除倉庫保護分支策略 |


### x gt repo branch protection set

設置倉庫保護分支策略


- **Usage**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo branch protection edit

修改倉庫保護分支策略


- **Usage**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標分支名稱或通配符 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | 允許推送名單 |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | 允許合併名單 |
| `--new_wildcard` &lt;wildcard&gt; | 更新新通配符 |


### x gt repo branch protection unset

移除倉庫保護分支策略


- **Usage**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標分支名稱或通配符 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
