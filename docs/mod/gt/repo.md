---
url: /mod/gt/repo.md
---
# x gt repo

倉庫管理

## Examples

羅列輸出當前用户倉庫

```sh
x gt repo ll
```

開啓交互式表格查看當前用户倉庫

```sh
x gt repo ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | 交互式表格顯示所屬地址倉庫 |
| [x gt repo browse](#x-gt-repo-browse) | 使用瀏覽器打開倉庫 |
| [x gt repo ll](#x-gt-repo-ll) | 羅列倉庫 |
| [x gt repo create](#x-gt-repo-create) | 創建倉庫 |
| [x gt repo edit](#x-gt-repo-edit) | 修改倉庫信息 |
| [x gt repo rename](#x-gt-repo-rename) | 重命名倉庫 |
| [x gt repo info](#x-gt-repo-info) | 顯示倉庫信息 |
| [x gt repo rm](#x-gt-repo-rm) | 刪除倉庫 |
| [x gt repo clear](#x-gt-repo-clear) | 清空倉庫 |
| [x gt repo cl](#x-gt-repo-cl) | 克隆 Gitee 倉庫 |
| [x gt repo fork](#x-gt-repo-fork) | 復刻 Gitee 倉庫 |
| [x gt repo apply](#x-gt-repo-apply) | 通過聲明配置管理倉庫 |
| [x gt repo collaborator](/mod/gt/repo-collaborator.md) | 倉庫成員管理 |
| [x gt repo pr](/mod/gt/repo-pr.md) | 倉庫 pull request 管理 |
| [x gt repo issue](/mod/gt/repo-issue.md) | 倉庫 issue 管理 |
| [x gt repo tag](/mod/gt/repo-tag.md) | 倉庫標籤管理 |
| [x gt repo push](/mod/gt/repo-push.md) | 倉庫推送規則管理 |
| [x gt repo hook](/mod/gt/repo-hook.md) | 倉庫鈎子管理 |
| [x gt repo page](/mod/gt/repo-page.md) | 倉庫 pages 服務管理 |
| [x gt repo commit](/mod/gt/repo-commit.md) | 倉庫提交管理 |
| [x gt repo branch](/mod/gt/repo-branch.md) | 倉庫分支管理 |
| [x gt repo release](/mod/gt/repo-release.md) | 倉庫發佈管理 |


### x gt repo ls

交互式表格顯示所屬地址倉庫



`x gt repo ls` 是一個多命令複合命令, 旨在方便快速使用
    * `x gt user repo ls`
    * `x gt org repo ls`
    * `x gt enterprise repo ls`



如果你需要更多控制指令, 請使用他們


- **Examples**:

開啓交互式表格查看當前用户倉庫

```sh
x gt repo ls
```

開啓交互式表格查看組織倉庫

```sh
x gt repo ls <org_path>
```

- **Usage**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 所屬空間地址 (默認所屬空間地址: 當前用户空間地址) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |


### x gt repo browse

使用瀏覽器打開倉庫



::: tip 設置環境變量 `BROWSER` 可以指定使用瀏覽器打開
`BROWSER="open -a '/Applications/Google Chrome.app'"`
:::


- **Usage**:

```sh
x gt repo browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gt repo ll

羅列倉庫



`x gt repo ls` 是一個多命令複合命令, 旨在方便快速使用
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

如果你需要更多控制指令或者編寫腳本, 請使用他們


- **Examples**:

羅列輸出當前用户倉庫

```sh
x gt repo ls
```

以列表的形式輸出組織倉庫

```sh
x gt repo ls <org_path>
```

- **Usage**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 所屬空間地址 (默認所屬空間地址: 當前用户空間地址) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--page` &lt;num&gt; | 目標頁碼 |
| `--per_page` &lt;num&gt; | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo create

創建倉庫



`x gt repo create` 是一個多命令複合命令, 旨在方便快速使用
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

如果你需要更多控制指令或者編寫腳本, 請使用他們


- **Examples**:

為當前用户創建 &lt;repo_name&gt; 的倉庫

```sh
x gt repo create <repo_name>
```

為&lt;org_path&gt;組織創建 &lt;repo_name&gt; 的倉庫

```sh
x gt repo create <org_path>/<repo_name>
```

- **Usage**:

```sh
x gt repo create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--access` &lt;private,public&gt; | 倉庫訪問權 |
| `-p`, `--path` &lt;path&gt; | 倉庫路徑 |
| `--description` &lt;desc&gt; | 倉庫描述 |
| `--homepage` &lt;url&gt; | 倉庫主頁 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--no_issue` | 不允許提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允許用户對倉庫進行評論 |
| `--auto_init` | 用 README 初始化倉庫 |


### x gt repo edit

修改倉庫信息


- **Examples**:

把 x-cmd 倉庫改為私人倉庫

```sh
x gt repo edit --access private user/x-cmd
```

把 x-cmd 倉庫重命名為 myrepo

```sh
x gt repo edit --name myrepo user/x-cmd
```

把 x-cmd 倉庫的默認分支切換成 main， 並關閉倉庫的issue 提交功能

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **Usage**:

```sh
x gt repo edit|ed [FLAGS] <#1>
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


### x gt repo rename

重命名倉庫


- **Usage**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫重命名 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |
| `--yes`, `-y` | 忽略命令列重命名攔截提示 |


### x gt repo info

顯示倉庫信息


- **Usage**:

```sh
x gt repo info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo rm

刪除倉庫


- **Usage**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | 忽略命令列刪除攔截提示 |


### x gt repo clear

清空倉庫


- **Usage**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | 忽略命令列刪除攔截提示 |


### x gt repo cl

克隆 Gitee 倉庫


- **Usage**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `#2` | 目錄 |


### x gt repo fork

復刻 Gitee 倉庫


- **Examples**:

複製 &lt;owner/repo&gt; 倉庫到當前用户倉庫中

```sh
x gt repo fork <owner/repo>
```

- **Usage**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標倉庫 &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 複製倉庫到組織 |
| `-p`, `--path` &lt;path&gt; | fork 後倉庫地址. (默認 源倉庫地址) |
| `--name` &lt;name&gt; | fork 後倉庫名稱. (默認 源倉庫名稱) |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo apply

通過聲明配置管理倉庫


- **Examples**:

使用 repo.yml 聲明配置管理倉庫

```sh
x gt repo apply ./repo.yml
```

使用 repo.yml 聲明配置管理倉庫, 並將配置中的用户 'bot' 別名為 'x-cmd-bot'

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

使用標準輸入流配置數據管理倉庫

```sh
cat ./repo.yml | x gt repo apply -
```

- **Usage**:

```sh
x gt repo apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 聲明式配置文件路徑(yml, json), stdin '-' |
| `#n` | 別名列表 |
