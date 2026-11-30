---
url: /mod/gh/repo.md
---
# x gh repo

倉庫管理

## Examples

羅列輸出當前用户倉庫

```sh
x gh repo ls
```

開啓交互式表格查看當前用户倉庫

```sh
x gh repo app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | 交互式表格顯示所屬地址倉庫 |
| [x gh repo ll](#x-gh-repo-ll) | 羅列倉庫 |
| [x gh repo info](#x-gh-repo-info) | 顯示倉庫信息 |
| [x gh repo create](#x-gh-repo-create) | 創建倉庫 |
| [x gh repo edit](#x-gh-repo-edit) | 修改倉庫信息 |
| [x gh repo rename](#x-gh-repo-rename) | 重命名倉庫 |
| [x gh repo rm](#x-gh-repo-rm) | 刪除倉庫 |
| [x gh repo browse](#x-gh-repo-browse) | 使用瀏覽器打開倉庫 |
| [x gh repo cl](#x-gh-repo-cl) | 克隆 GitHub 倉庫 |
| [x gh repo fork](#x-gh-repo-fork) | 復刻 GitHub 倉庫 |
| [x gh repo download](#x-gh-repo-download) | 下載 GitHub 倉庫源碼快照 |
| [x gh repo apply](#x-gh-repo-apply) | 通過聲明配置管理倉庫 |
| [x gh repo team](#x-gh-repo-team) | 羅列倉庫的團隊列表 |
| [x gh repo collaborator](/mod/gh/repo-collaborator.md) | 倉庫成員管理 |
| [x gh repo file](/mod/gh/repo-file.md) | 倉庫文件管理 |
| [x gh repo pr](/mod/gh/repo-pr.md) | 倉庫 pull request 管理 |
| [x gh repo hook](/mod/gh/repo-hook.md) | 倉庫鈎子管理 |
| [x gh repo branch](/mod/gh/repo-branch.md) | 倉庫分支管理 |
| [x gh repo tag](/mod/gh/repo-tag.md) | 倉庫標籤管理 |
| [x gh repo release](/mod/gh/repo-release.md) | 倉庫發佈管理 |
| [x gh repo label](/mod/gh/repo-label.md) | 倉庫 issue 標籤管理 |
| [x gh repo topic](/mod/gh/repo-topic.md) | 倉庫的主題分類管理 |


### x gh repo ls

交互式表格顯示所屬地址倉庫



`x gh repo ls` 是一個多命令複合命令, 旨在方便快速使用
* `x gh user repo ls`
* `x gh org repo ls`



如果你需要更多控制指令, 請使用他們


- **Examples**:

開啓交互式表格查看當前用户倉庫

```sh
x gh repo ls
```

開啓交互式表格查看組織倉庫

```sh
x gh repo ls <org_path>
```

用交互式 UI 列出當前所有公開倉庫

```sh
x gh repo ls --type public
```

用交互式 UI, 根據創建時間，列出當前所有公開倉庫

```sh
x gh repo ls --type public --sort created
```

- **Usage**:

```sh
x gh repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 所屬地址 |


### x gh repo ll

羅列倉庫



`x gh repo ll` 是一個多命令複合命令, 旨在方便快速使用
* `x gh user repo ll`
* `x gh org  repo ll`

如果你需要更多控制指令或者編寫腳本, 請使用他們


- **Examples**:

以列表的形式輸出當前用户倉庫

```sh
x gh repo ll
```

以列表的形式輸出組織倉庫

```sh
x gh repo ll <org_path>
```

用終端表格, 列出當前所有公開倉庫

```sh
x gh repo ll --type public
```

用終端表格, 根據創建時間，列出當前所有公開倉庫

```sh
x gh repo ll --type public --sort created
```

- **Usage**:

```sh
x gh repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 所屬地址 |


### x gh repo info

顯示倉庫信息


- **Examples**:

查看 x-cmd 倉庫的信息

```sh
x gh repo info x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gh repo create

創建倉庫



`x gh repo create` 是一個多命令複合命令, 旨在方便快速使用
* `x gh user repo create`
* `x gh org repo create`

如果你需要更多控制指令或者編寫腳本, 請使用他們


- **Examples**:

創建一個名為 x-cmd 的公開倉庫

```sh
x gh repo create --access public x-cmd
```

創建一個 license 為 BSD-2-Clause, 倉庫描述為 "it is my repo" 的, 倉庫名為 x-cmd 的倉庫

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **Usage**:

```sh
x gh repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gh repo edit

修改倉庫信息


- **Examples**:

把 x-cmd 倉庫改為私人倉庫

```sh
x gh repo edit --access private user/x-cmd
```

把 x-cmd 倉庫重命名為 myrepo

```sh
x gh repo edit --name myrepo user/x-cmd
```

把 x-cmd 倉庫的默認分支切換成 main， 並關閉倉庫的issue 提交功能

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **Usage**:

```sh
x gh repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gh repo rename

重命名倉庫


- **Examples**:

重命名倉庫 &lt;owner&gt;/&lt;old_name&gt; =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **Usage**:

```sh
x gh repo rename <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫重命名 |


### x gh repo rm

刪除倉庫


- **Examples**:

刪除 &lt;owner&gt;/&lt;repo&gt; 倉庫

```sh
x gh repo rm <owner>/<repo>
```

- **Usage**:

```sh
x gh repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gh repo browse

使用瀏覽器打開倉庫


- **Usage**:

```sh
x gh repo browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gh repo cl

克隆 GitHub 倉庫


- **Usage**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `#2` | 目錄 |


### x gh repo fork

復刻 GitHub 倉庫


- **Examples**:

複製 &lt;owner/repo&gt; 倉庫到當前用户倉庫中

```sh
x gh repo fork <owner/repo>
```

- **Usage**:

```sh
x gh repo fork <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標倉庫 &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |


### x gh repo download

下載 GitHub 倉庫源碼快照


- **Examples**:

下載 &lt;owner&gt;/&lt;repo&gt; 倉庫默認分支的 tar 壓縮包快照於當前目錄

```sh
x gh repo download <owner>/<repo>
```

下載 &lt;owner&gt;/&lt;repo&gt; 倉庫並指定的提交指針 &lt;commit SHA&#124;branch&#124;tag&gt; 的 zip 壓縮包快照於當前目錄

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

下載 &lt;owner&gt;/&lt;repo&gt; 倉庫並解壓倉庫文件到 &lt;dir&gt; 目錄路徑

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **Usage**:

```sh
x gh repo download <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; (默認分支) 或 &lt;所屬空間地址&gt;/&lt;倉庫地址&gt;@&lt;提交對象的指針&gt; |
| `#2` | .tar.gz 或 .zip 壓縮包文件路徑 或 解壓倉庫文件到指定目錄路徑 |


### x gh repo apply

通過聲明配置管理倉庫


- **Examples**:

使用 repo.yml 聲明配置管理倉庫

```sh
x gh repo apply ./repo.yml
```

使用 repo.yml 聲明配置管理倉庫, 並將配置中的別名用户 'bot' 替換為 'x-cmd-bot'

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

使用標準輸入流配置數據管理倉庫

```sh
cat ./repo.yml | x gh repo apply -
```

- **Usage**:

```sh
x gh repo apply <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 聲明式配置文件路徑(yml, json), stdin '-' |
| `#n` | 別名替換列表 |


### x gh repo team

羅列倉庫的團隊列表


- **Usage**:

```sh
x gh repo team
```