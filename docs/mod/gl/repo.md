---
url: /mod/gl/repo.md
---
# x gl repo

倉庫管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | 列出所有者的倉庫 |
| [x gl repo export](#x-gl-repo-export) | 導出倉庫的 CSV 數據 |
| [x gl repo create](#x-gl-repo-create) | 創建項目 |
| [x gl repo edit](#x-gl-repo-edit) | 設置倉庫配置 |
| [x gl repo cl](#x-gl-repo-cl) | 克隆 Gitlab 倉庫 |
| [x gl repo member](/mod/gl/repo-member.md) | 倉庫成員管理 |
| [x gl repo release](/mod/gl/repo-release.md) | 項目發行版本管理 |
| [x gl repo mr](/mod/gl/repo-mr.md) | 項目合併請求管理 |
| [x gl repo hook](/mod/gl/repo-hook.md) | 倉庫鈎子管理 |
| [x gl repo rename](#x-gl-repo-rename) | 重命名倉庫 |
| [x gl repo apply](#x-gl-repo-apply) | 通過聲明配置來管理倉庫 |
| [x gl repo branch](/mod/gl/repo-branch.md) | 倉庫分支管理 |
| [x gl repo info](#x-gl-repo-info) | 顯示倉庫的詳細信息 |
| [x gl repo rm](#x-gl-repo-rm) | 刪除倉庫 |
| [x gl repo tag](/mod/gl/repo-tag.md) | 倉庫標記管理 |
| [x gl repo label](/mod/gl/repo-label.md) | 倉庫標籤管理 |


### x gl repo ls

列出所有者的倉庫


- **Usage**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 所有者路徑（默認為當前用户） |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` |  | 倉庫可見性 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owned` | 用户擁有的 |
| `--page` | 目標頁碼 |
| `--per_page` | 每頁數據量 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo export

導出倉庫的 CSV 數據


- **Usage**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户路徑（默認為經過身份驗證的用户） |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` |  | 倉庫可見性 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--owned` | 用户擁有的 |


### x gl repo create

創建項目


- **Examples**:

給當前用户創建 &lt;repo_name&gt; 公開項目

```sh
x gl repo create --visibility public <repo_name>
```

給 &lt;group_path&gt; 組織創建 &lt;repo_name&gt; 項目

```sh
x gl repo create --group <group_path> <repo_name>
```

給 &lt;group_path&gt; 組織創建 &lt;repo_name&gt; 項目

```sh
x gl repo create <group_path>/<repo_name>
```

- **Usage**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 項目名稱 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | 項目可見權限級別設置 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | 項目路徑 |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | 項目的所屬空間地址或.id=所屬空間 ID |
| `--default_branch` &lt;branch&gt; | 項目的默認分支 |
| `--tag_list` &lt;tag1,tag2&gt; | 項目標籤列表 |
| `--description` &lt;str&gt; | 項目簡介 |
| `--ci_config_path` &lt;path&gt; | CI 配置文件路徑 |
| `--initialize_with_readme` &lt;path&gt; | 是否創建僅包含 README.md 文件的 Git 倉庫 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo edit

設置倉庫配置


- **Usage**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--visibility` |  | 查看倉庫可見性級別 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | 倉庫的標記列表 |
| `--description` | 簡短的倉庫信息描述 |
| `--default_branch` | 默認分支名稱 |
| `--name` | 倉庫的名稱 |
| `-p`, `--path` | 倉庫的自定義倉庫名稱 |
| `-ci_config_path` | CI 配置文件的路徑 |
| `--yes`, `-y` | 忽略刪除提示攔截 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo cl

克隆 Gitlab 倉庫


- **Usage**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;項目地址&gt; (默認所屬空間地址: 當前用户空間地址) |
| `#2` | 目錄 |


### x gl repo rename

重命名倉庫


- **Usage**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 新倉庫名 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; |
| `--yes`, `-y` | 忽略命令列重命名攔截提示 |


### x gl repo apply

通過聲明配置來管理倉庫


- **Usage**:

```sh
x gl repo apply
```

### x gl repo info

顯示倉庫的詳細信息


- **Usage**:

```sh
x gl repo info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--license` | 包括項目許可證數據 |
| `--statistics` | 包括項目統計信息。僅適用於報告者或更高級別的角色成員 |
| `--with_custom_attributes` | 在響應中包含自定義屬性。（僅限管理員） |


### x gl repo rm

刪除倉庫


- **Usage**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yes`, `-y` | 忽略刪除提示攔截 |
