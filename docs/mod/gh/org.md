---
url: /mod/gh/org.md
---
# x gh org

組織管理

## Examples

羅列當前用户參與的所有組織

```sh
x gh org ls
```

添加 &lt;user&gt; 成員到 &lt;org&gt; 中，並賦予管理員權限

```sh
x gh org membership add --org <org> --role admin <user>
```

用交互式 UI 列出 x-cmd 組織下所有公開的倉庫

```sh
x gh org repo ls --type public x-cmd
```

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gh org repo create <org_path>/<repo_name>
```

查看 x-cmd 組織中標籤是 bug, 並且已經關閉的 issue

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | 羅列所有組織 |
| [x gh org info](#x-gh-org-info) | 顯示組織信息 |
| [x gh org membership](#x-gh-org-membership) | 組織成員管理 |
| [x gh org repo](#x-gh-org-repo) | 組織倉庫管理 |
| [x gh org issue](#x-gh-org-issue) | 羅列組織 issue |
| [x gh org apply](#x-gh-org-apply) | 通過聲明配置來管理組織 |


### x gh org ls

羅列所有組織


- **Examples**:

羅列當前用户參與的所有組織

```sh
x gh org ls
```

羅列 &lt;user&gt; 用户參與的所有組織

```sh
x gh org ls --user <user>
```

- **Usage**:

```sh
x gh org ls
```

### x gh org info

顯示組織信息


- **Examples**:

查看 x-cmd 組織的信息

```sh
x gh org info x-cmd
```

- **Usage**:

```sh
x gh org info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x gh org membership

組織成員管理


- **Examples**:

用交互式 UI 列出所有組織成員

```sh
x gh org membership ls --org x-cmd
```

添加 &lt;user&gt; 成員到 &lt;org&gt; 中，並賦予管理員權限

```sh
x gh org membership add --org <org> --role admin <user>
```

刪除 &lt;org&gt; 組織中的 &lt;user&gt; 成員

```sh
x gh org membership rm --org <org> <user>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | 開啓交互式表格查看組織成員 |
| [x gh org membership ll](#x-gh-org-membership-ll) | 羅列組織成員 |
| [x gh org membership add](#x-gh-org-membership-add) | 添加組織成員 |
| [x gh org membership edit](#x-gh-org-membership-edit) | 更新組織成員身份角色 |
| [x gh org membership info](#x-gh-org-membership-info) | 顯示團隊成員信息 |
| [x gh org membership rm](#x-gh-org-membership-rm) | 刪除組織成員 |


### x gh org membership ls

開啓交互式表格查看組織成員


- **Examples**:

用交互式 UI 列出 x-cmd 組織的所有成員

```sh
x gh org membership ls --org x-cmd
```

- **Usage**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

羅列組織成員


- **Examples**:

用終端表格列出 x-cmd 組織的所有成員

```sh
x gh org membership ll --org x-cmd
```

- **Usage**:

```sh
x gh org membership|member ll
```

### x gh org membership add

添加組織成員


- **Examples**:

添加 &lt;user&gt; 成員到 &lt;org&gt; 中

```sh
x gh org membership add --org <org> <user>
```

添加 &lt;user&gt; 成員到 &lt;org&gt; 中，並賦予管理員權限

```sh
x gh org membership add --org <org> --role admin <user>
```

- **Usage**:

```sh
x gh org membership|member add <#n> <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 用户空間地址 |
| `#1` | 用户空間地址 |


### x gh org membership edit

更新組織成員身份角色


- **Examples**:

修改 &lt;org&gt; 組織中的 &lt;user&gt; 成員為管理員權限

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **Usage**:

```sh
x gh org membership|member edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gh org membership info

顯示團隊成員信息


- **Examples**:

查看 &lt;org&gt; 組織中的 &lt;user&gt; 成員信息

```sh
x gh org membership info --org <org> <user>
```

- **Usage**:

```sh
x gh org membership|member info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gh org membership rm

刪除組織成員


- **Examples**:

刪除 &lt;org&gt; 組織中的 &lt;user&gt; 成員

```sh
x gh org membership rm --org <org> <user>
```

- **Usage**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |
| `#n` | 用户空間地址 |


### x gh org repo

組織倉庫管理


- **Examples**:

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gh org repo create <org_path>/<repo_name>
```

把 x-cmd 倉庫改為私人倉庫

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | 交互式表格顯示組織倉庫 |
| [x gh org repo ll](#x-gh-org-repo-ll) | 列出組織倉庫 |
| [x gh org repo create](#x-gh-org-repo-create) | 創建組織倉庫 |
| [x gh org repo edit](#x-gh-org-repo-edit) | 修改組織倉庫信息 |


### x gh org repo ls

交互式表格顯示組織倉庫



::: tip `--type` 過濾返回指定存儲庫的類型:
* forks: 返回拷貝類型倉庫
* sources: 返回除拷貝類型的自建源倉庫
* member: 返回作為成員的倉庫
:::


- **Examples**:

用交互式 UI 列出 x-cmd 組織下所有公開的倉庫

```sh
x gh org repo ls --type public x-cmd
```

- **Usage**:

```sh
x gh org repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x gh org repo ll

列出組織倉庫



::: tip `--type` 過濾返回指定存儲庫的類型:
* forks: 返回拷貝類型倉庫
* sources: 返回除拷貝類型的自建源倉庫
* member: 返回作為成員的倉庫
:::


- **Examples**:

用終端表格列出 x-cmd 組織下所有公開的倉庫

```sh
x gh org repo ll --type public x-cmd
```

- **Usage**:

```sh
x gh org repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 組織路徑 |


### x gh org repo create

創建組織倉庫


- **Examples**:

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gh org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 組織中創建 &lt;repo_name&gt; 倉庫

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **Usage**:

```sh
x gh org repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


### x gh org repo edit

修改組織倉庫信息


- **Examples**:

把 x-cmd 倉庫改為私人倉庫

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

把 x-cmd 倉庫重命名為 myrepo

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **Usage**:

```sh
x gh org repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gh org issue

羅列組織 issue


- **Examples**:

列出 x-cmd 組織下的 issue

```sh
x gh org issue --org x-cmd
```

查看 x-cmd 組織中標籤是 bug, 並且已經關閉的 issue

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **Usage**:

```sh
x gh org issue
```

### x gh org apply

通過聲明配置來管理組織


- **Examples**:

使用 org.yml 聲明配置管理組織

```sh
x gh org apply ./org.yml
```

使用 org.yml 聲明配置管理組織, 並將配置中的別名用户 'bot' 替換為 'x-cmd-bot'

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

使用標準輸入流配置數據管理組織

```sh
cat ./org.yml | x gh org apply -
```

- **Usage**:

```sh
x gh org apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 聲明式配置文件路徑(yml, json), stdin '-' |
| `#n` | 別名替換列表 |
