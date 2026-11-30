---
url: /mod/gt/repo-collaborator.md
---
# x gt repo collaborator

倉庫成員管理

## Examples

以列表格式羅列倉庫 &lt;owner&gt;/&lt;repo&gt; 的成員

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | 開啓交互式表格查看倉庫成員 |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | 羅列倉庫成員 |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | 添加倉庫成員 |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | 修改倉庫成員權限 |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | 移除倉庫成員 |


### x gt repo collaborator ls

開啓交互式表格查看倉庫成員


- **Examples**:

開啓交互式表格查看當前用户倉庫 &lt;repo&gt; 中的倉庫成員

```sh
x gt repo collaborator ls --repo <repo>
```

開啓交互式表格查看 &lt;org_path&gt;/&lt;repo&gt; 組織倉庫中的倉庫成員

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Usage**:

```sh
x gt repo collaborator ls [FLAGS]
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


### x gt repo collaborator ll

羅列倉庫成員


- **Examples**:

羅列當前用户倉庫 &lt;repo&gt; 中的倉庫成員

```sh
x gt repo collaborator ls --repo <repo>
```

羅列 &lt;org_path&gt;/&lt;repo&gt; 組織倉庫中的倉庫成員

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Usage**:

```sh
x gt repo collaborator ll [FLAGS]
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


### x gt repo collaborator add

添加倉庫成員


- **Examples**:

添加 &lt;user&gt; 成員到 &lt;org&gt;/&lt;repo&gt; 之中. 並賦予推送 &lt;push&gt; 權限

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--permission`, `-p` | 成員權限 |
| `--repo`, `-r` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo collaborator edit

修改倉庫成員權限



::: danger
受 Gitee 接口影響無法修改個人權限
:::


- **Examples**:

修改&lt;org&gt;/&lt;repo&gt; 之中的 &lt;user&gt; 成員權限為 push 權限

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | 成員權限 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gt repo collaborator rm

移除倉庫成員


- **Usage**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--yes`, `-y` | 忽略命令列刪除攔截提示 |
