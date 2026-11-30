---
url: /mod/gt/enterprise.md
---
# x gt enterprise

企業管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | 列出所有授權用户所屬的企業 |
| [x gt enterprise info](#x-gt-enterprise-info) | 顯示企業詳情信息 |
| [x gt enterprise repo](#x-gt-enterprise-repo) | 企業倉庫管理 |
| [x gt enterprise member](#x-gt-enterprise-member) | 企業成員管理 |
| [x gt enterprise issue](#x-gt-enterprise-issue) | 企業 issue 管理 |


### x gt enterprise ls

列出所有授權用户所屬的企業


- **Usage**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

顯示企業詳情信息


- **Usage**:

```sh
x gt enterprise|ent info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 企業空間地址 |


### x gt enterprise repo

企業倉庫管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | 列出企業倉庫 |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | 交互式表格顯示企業倉庫 |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | 創建企業倉庫 |


### x gt enterprise repo ls

列出企業倉庫


- **Usage**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 企業空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | 倉庫類型過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--direct` | 僅獲取直接關聯的倉庫 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt enterprise repo ll

交互式表格顯示企業倉庫


- **Usage**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 企業空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | 倉庫類型過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--direct` | 僅獲取直接關聯的倉庫 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt enterprise repo create

創建企業倉庫


- **Examples**:

在 &lt;enterprise&gt; 企業中創建 &lt;repo_name&gt; 倉庫

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

在 &lt;enterprise&gt; 企業中創建 &lt;repo_name&gt; 倉庫

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **Usage**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | 企業空間地址 |
| `-p`, `--path` &lt;repo_path&gt; | 倉庫路徑 |
| `--access` &lt;private,public,innerSource&gt; | 倉庫訪問權限 |
| `--description` &lt;desc&gt; | 倉庫描述 |
| `--homepage` &lt;url&gt; | 倉庫主頁 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--project_creator` &lt;username&gt; | 倉庫負責人 |
| `--members` &lt;login or email(separator ,)&gt; | 添加成員(用户空間地址或電子郵件) |
| `--no_issue` | 不允許提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允許用户對倉庫進行評論 |
| `--auto_init` | 用 README 初始化倉庫 |
| `--outsourced` | 指定倉庫為外包倉庫 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt enterprise member

企業成員管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | 開啓交互式表格查看企業成員 |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | 羅列企業成員 |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | 添加企業成員 |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | 修改成員信息 |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | 顯示企業成員信息 |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | 刪除成員 |


### x gt enterprise member ls

開啓交互式表格查看企業成員


- **Usage**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企業空間地址 |
| `--role` &lt;all&#124;member&#124;admin&gt; | 角色類型過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt enterprise member ll

羅列企業成員


- **Usage**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企業空間地址 |
| `--role` &lt;all&#124;member&#124;admin&gt; | 角色類型過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt enterprise member add

添加企業成員


- **Usage**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企業空間地址 |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | 成員角色 |
| `--email` &lt;email&gt; | 成員電子郵件 |
| `--name` &lt;mark_name&gt; | 會員真實姓名(備註名稱) |


### x gt enterprise member edit

修改成員信息


- **Usage**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gt enterprise member info

顯示企業成員信息


- **Usage**:

```sh
x gt enterprise|ent member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gt enterprise member rm

刪除成員


- **Usage**:

```sh
x gt enterprise|ent member rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gt enterprise issue

企業 issue 管理


- **Examples**:

羅列出 &lt;enterprise&gt; 企業中 &lt;username&gt; 作為負責人的待辦狀態 issue

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | 羅列企業 issue |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | 獲取企業 issue 詳細信息 |


### x gt enterprise issue ls

羅列企業 issue


- **Usage**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企業空間地址 |
| `--direction` &lt;asc,desc&gt; | 排序方向 |
| `--sort` &lt;created,updated&gt; | 排序方式 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 狀態 |
| `--labels` &lt;label(separator ,)&gt; | 標籤過濾 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--assignee` &lt;username&gt; | 負責人 |
| `--creator` &lt;username&gt; | 創建者 |
| `--program` &lt;project_name&gt; | 所屬項目名稱 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt enterprise issue info

獲取企業 issue 詳細信息


- **Usage**:

```sh
x gt enterprise|ent issue info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | issue 編號(區分大小寫，無需添加 # 號) |
