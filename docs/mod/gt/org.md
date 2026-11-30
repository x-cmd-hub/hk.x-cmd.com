---
url: /mod/gt/org.md
---
# x gt org

組織管理

## Examples

羅列當前用户參與的所有組織

```sh
x gt org ls
```

添加 &lt;user&gt; 成員到 &lt;org&gt; 中，並賦予管理員權限

```sh
x gt org membership add --org <org> --role admin <user>
```

用交互式 UI 列出 x-cmd 組織下所有公開的倉庫

```sh
x gt org repo ls --type public x-cmd
```

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gt org repo create <org_path>/<repo_name>
```

查看 x-cmd 組織中標籤是 bug, 並且已經關閉的 issue

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | 羅列所有組織 |
| [x gt org info](#x-gt-org-info) | 顯示組織信息 |
| [x gt org create](#x-gt-org-create) | 創建組織 |
| [x gt org membership](#x-gt-org-membership) | 組織成員管理 |
| [x gt org repo](#x-gt-org-repo) | 組織倉庫管理 |
| [x gt org issue](#x-gt-org-issue) | 羅列組織 issue |
| [x gt org apply](#x-gt-org-apply) | 通過聲明配置來管理組織 |


### x gt org ls

羅列所有組織


- **Examples**:

羅列當前用户參與的所有組織

```sh
x gt org ls
```

- **Usage**:

```sh
x gt org ls
```

### x gt org info

顯示組織信息


- **Examples**:

查看 x-cmd 組織的信息

```sh
x gt org info x-cmd
```

- **Usage**:

```sh
x gt org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x gt org create

創建組織


- **Examples**:

創建一個名為 &lt;org&gt; 的組織

```sh
x gt org create <org>
```

- **Usage**:

```sh
x gt org create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織名稱 |


### x gt org membership

組織成員管理


- **Examples**:

用交互式 UI 列出所有組織成員

```sh
x gt org membership ls --org x-cmd
```

添加 &lt;user&gt; 成員到 &lt;org&gt; 中，並賦予管理員權限

```sh
x gt org membership add --org <org> --role admin <user>
```

刪除 &lt;org&gt; 組織中的 &lt;user&gt; 成員

```sh
x gt org membership rm --org <org> <user>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | 開啓交互式表格查看組織成員 |
| [x gt org membership ll](#x-gt-org-membership-ll) | 羅列組織成員 |
| [x gt org membership info](#x-gt-org-membership-info) | 顯示團隊成員信息 |
| [x gt org membership add](#x-gt-org-membership-add) | 添加組織成員 |
| [x gt org membership edit](#x-gt-org-membership-edit) | 更新組織成員身份角色 |
| [x gt org membership rm](#x-gt-org-membership-rm) | 刪除組織成員 |


### x gt org membership ls

開啓交互式表格查看組織成員


- **Examples**:

用交互式 UI 列出 x-cmd 組織的所有成員

```sh
x gt org membership ls --org x-cmd
```

- **Usage**:

```sh
x gt org membership|member ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織空間地址 |
| `--role` &lt;all,member,admin"&gt; | 成員角色過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt org membership ll

羅列組織成員


- **Examples**:

用終端表格列出 x-cmd 組織的所有成員

```sh
x gt org membership ll --org x-cmd
```

- **Usage**:

```sh
x gt org membership|member ll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織空間地址 |
| `--role` &lt;all,member,admin"&gt; | 成員角色過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 csv 格式輸出獲取數據 |
| `--yml` | 以 yml 格式輸出獲取數據 |


### x gt org membership info

顯示團隊成員信息


- **Examples**:

查看 &lt;org&gt; 組織中的 &lt;user&gt; 成員信息

```sh
x gt org membership info --org <org> <user>
```

- **Usage**:

```sh
x gt org membership|member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gt org membership add

添加組織成員


- **Examples**:

添加 &lt;user&gt; 成員到 &lt;org&gt; 中

```sh
x gt org membership add --org <org> <user>
```

添加 &lt;user&gt; 成員到 &lt;org&gt; 中，並賦予管理員權限

```sh
x gt org membership add --org <org> --role admin <user>
```

- **Usage**:

```sh
x gt org membership|member add <#n> <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |
| `#1` | 用户空間地址 |


### x gt org membership edit

更新組織成員身份角色


- **Examples**:

修改 &lt;org&gt; 組織中的 &lt;user&gt; 成員為管理員權限

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **Usage**:

```sh
x gt org membership|member edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gt org membership rm

刪除組織成員


- **Examples**:

刪除 &lt;org&gt; 組織中的 &lt;user&gt; 成員

```sh
x gt org membership rm --org <org> <user>
```

- **Usage**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |
| `#n` |  |


### x gt org repo

組織倉庫管理


- **Examples**:

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gt org repo create <org_path>/<repo_name>
```

把 x-cmd 倉庫改為私人倉庫

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | 交互式表格顯示組織倉庫 |
| [x gt org repo ll](#x-gt-org-repo-ll) | 列出組織倉庫 |
| [x gt org repo create](#x-gt-org-repo-create) | 創建組織倉庫 |
| [x gt org repo edit](#x-gt-org-repo-edit) | 修改組織倉庫信息 |


### x gt org repo ls

交互式表格顯示組織倉庫


- **Examples**:

用交互式 UI 列出 x-cmd 組織下所有公開的倉庫

```sh
x gt org repo ls --type public x-cmd
```

- **Usage**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | 倉庫類型過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt org repo ll

列出組織倉庫


- **Examples**:

用終端表格列出 x-cmd 組織下所有公開的倉庫

```sh
x gt org repo ll --type public x-cmd
```

- **Usage**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | 倉庫類型過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt org repo create

創建組織倉庫


- **Examples**:

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gt org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織空間路徑 |
| `-p`, `--path` &lt;path&gt; | 倉庫路徑 |
| `--description` &lt;desc&gt; | 倉庫描述 |
| `--homepage` &lt;url&gt; | 倉庫主頁 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--no_issue` | 不允許提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允許用户對倉庫進行評論 |
| `--auto_init` | 用 README 初始化倉庫 |


### x gt org repo edit

修改組織倉庫信息


- **Examples**:

把 x-cmd 倉庫改為私人倉庫

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

把 x-cmd 倉庫重命名為 myrepo

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **Usage**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` &lt;rename&gt; | 倉庫重命名 |
| `--access` &lt;private,public&gt; | 倉庫訪問權限 |
| `-p`, `--path` &lt;path&gt; | 倉庫路徑 |
| `--description` &lt;desc&gt; | 倉庫描述 |
| `--homepage` &lt;url&gt; | 倉庫主頁 |
| `--default_branch` &lt;branch_name&gt; | 倉庫默認分支 |
| `--default_merge_method` &lt;way&gt; | 默認合併 Pull Request 的方式 |
| `--no_issue` | 不允許提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允許用户對倉庫進行評論 |
| `--no_security_hole` | 不公開 issue(可見倉庫成員, 企業成員) |
| `--no_pull_requests` | 不接受合併請求 |
| `--no_online_edit` | 不允許在線編輯 |
| `--no_lightweight_pr` | 不接受輕量級 pull request |
| `--yes`, `-y` | 忽略命令列更換私有訪問攔截提示 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt org issue

羅列組織 issue


- **Examples**:

列出 x-cmd 組織下的 issue

```sh
x gt org issue --org x-cmd
```

查看 x-cmd 組織中標籤是 bug, 並且已經關閉的 issue

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **Usage**:

```sh
x gt org issue [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織路徑 |
| `--direction` &lt;asc,desc&gt; | 排序方向 |
| `--sort` &lt;created,updated&gt; | 排序方式 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 狀態 |
| `--filter` &lt;assigned,created,all&gt; | issue 篩選 |
| `--labels` &lt;label(separator ,)&gt; | 標籤過濾 |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt org apply

通過聲明配置來管理組織


- **Examples**:

使用 org.yml 聲明配置管理組織

```sh
x gt org apply ./org.yml
```

使用 org.yml 聲明配置管理組織, 並將配置中的用户 'bot' 別名為 'x-cmd-bot'

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

使用標準輸入流配置數據管理組織

```sh
cat ./org.yml | x gt org apply -
```

- **Usage**:

```sh
x gt org apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 聲明式配置文件路徑(yml, json), stdin '-' |
| `#n` | 別名列表 |
