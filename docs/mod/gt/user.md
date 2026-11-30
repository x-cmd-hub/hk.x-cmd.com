---
url: /mod/gt/user.md
---
# x gt user

用户管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | 輸出用户信息 |
| [x gt user email](#x-gt-user-email) | 羅列當前用户郵件列表 |
| [x gt user issue](#x-gt-user-issue) | 羅列當前用户 issue |
| [x gt user ssh](#x-gt-user-ssh) | 用户公鑰管理 |
| [x gt user repo](#x-gt-user-repo) | 用户倉庫管理 |


### x gt user info

輸出用户信息


- **Examples**:

輸出當前用户的信息

```sh
x gt user info
```

輸出 &lt;username&gt; 用户公開的信息

```sh
x gt user info <username>
```

- **Usage**:

```sh
x gt user info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt user email

羅列當前用户郵件列表


- **Usage**:

```sh
x gt user email [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt user issue

羅列當前用户 issue


- **Usage**:

```sh
x gt user issue [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | issue 篩選 |
| `--state` &lt;state&gt; | issue 狀態 |
| `--direction` &lt;desc,asc&gt; | 排序方向 |
| `--labels` &lt;labels(separator ,)&gt; | 標籤過濾 |
| `--since` &lt;ISO 8601&gt; | 起始的更新時間 |
| `--schedule` &lt;ISO 8601&gt; | 計劃開始日期 |
| `--deadline` &lt;ISO 8601&gt; | 計劃截止日期 |
| `--created_at` &lt;ISO 8601&gt; | issue 創建時間 |
| `--finished_at` &lt;ISO 8601&gt; | issue 完成時間 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt user ssh

用户公鑰管理


- **Examples**:

羅列當前用户 SSH 公鑰

```sh
x gt user ssh ls
```

使用標準輸入流創建 Gitee SSH 公鑰

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | 羅列用户 SSH 公鑰 |
| [x gt user ssh create](#x-gt-user-ssh-create) | 創建 SSH 公鑰給當前用户 |
| [x gt user ssh info](#x-gt-user-ssh-info) | 輸出當前用户公鑰詳細信息 |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | 移除 SSH 公鑰 |


### x gt user ssh ls

羅列用户 SSH 公鑰


- **Usage**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定用户名. 默認為當前用户 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt user ssh create

創建 SSH 公鑰給當前用户


- **Examples**:

為當前用户創建 &lt;title&gt; 描述信息的 SSH 公鑰

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

使用標準輸入流創建 Gitee SSH 公鑰

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Usage**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 公鑰, stdin '-' |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--title` &lt;title&gt; | 公鑰描述名稱. 默認為當前公鑰前綴 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt user ssh info

輸出當前用户公鑰詳細信息


- **Usage**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 公鑰ID (可通過 `x gt user ssh ls` 獲取) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt user ssh rm

移除 SSH 公鑰


- **Usage**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 公鑰ID (可通過 `x gt user ssh ls` 獲取) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | 忽略命令列刪除攔截提示 |


### x gt user repo

用户倉庫管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | 羅列用户倉庫 |
| [x gt user repo ls](#x-gt-user-repo-ls) | 開啓交互式表格查看用户倉庫 |
| [x gt user repo create](#x-gt-user-repo-create) | 創建當前用户倉庫 |


### x gt user repo ll

羅列用户倉庫


- **Examples**:

羅列當前用户授權倉庫

```sh
x gt user repo ls
```

羅列 &lt;username&gt; 用户倉庫

```sh
x gt user repo ls <username>
```

- **Usage**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | 倉庫類型過濾 |
| `--affiliation` &lt;owner,organization_member...&gt; | 用户倉庫關係過濾 |
| `--direction` &lt;direction_way&gt; | 排序方向 |
| `--sort` &lt;sort_way&gt; | 排序方式 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt user repo ls

開啓交互式表格查看用户倉庫


- **Examples**:

開啓交互式表格查看當前用户倉庫

```sh
x gt user repo ls
```

開啓交互式表格查看 &lt;username&gt; 用户倉庫

```sh
x gt user repo ls <username>
```

- **Usage**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | 倉庫類型過濾 |
| `--affiliation` &lt;owner,organization_member...&gt; | 用户倉庫關係過濾 |
| `--direction` &lt;direction_way&gt; | 排序方向 |
| `--sort` &lt;sort_way&gt; | 排序方式 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |


### x gt user repo create

創建當前用户倉庫


- **Usage**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--access` &lt;private,public&gt; | 倉庫訪問權限 |
| `-p`, `--path` &lt;path&gt; | 倉庫路徑 |
| `--description` &lt;desc&gt; | 倉庫描述 |
| `--homepage` &lt;url&gt; | 倉庫主頁 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--no_issue` | 不允許提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允許用户對倉庫進行評論 |
| `--auto_init` | 用 README 初始化倉庫 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
