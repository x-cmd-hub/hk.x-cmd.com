---
url: /mod/gl/repo-release.md
---
# x gl repo release

項目發行版本管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | 羅列項目發行版本 |
| [x gl repo release create](#x-gl-repo-release-create) | 創建項目發行版本 |
| [x gl repo release info](#x-gl-repo-release-info) | 顯示倉庫的詳細信息 |
| [x gl repo release edit](#x-gl-repo-release-edit) | 編輯發佈信息 |
| [x gl repo release rm](#x-gl-repo-release-rm) | 刪除倉庫發佈內容 |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | 發佈附件管理 |


### x gl repo release ls

羅列項目發行版本


- **Usage**:

```sh
x gl repo release ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release create

創建項目發行版本


- **Examples**:

基於 v1.0.0 標籤為 &lt;owner/repo&gt; 項目創建發行版本

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **Usage**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 創建版本的標籤 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--ref` | commit SHA, tag 標籤名, 分支名 |
| `--name` &lt;relese_name&gt; | 發行版本名稱 (默認為標籤名) |
| `--description` &lt;relese_desc(support markdown)&gt; | 發行版本描述 |
| `--milestones` &lt;str&gt; | 與版本關聯的每個里程碑的標題 |
| `--assets_links` &lt;JSON str (stdin -)&gt; | 預置附件資源鏈接集合 JSON 對象 |
| `--released_at` &lt;ISO 8601&gt; | 發行時間 (默認為當前時間) |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release info

顯示倉庫的詳細信息


- **Usage**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 與發佈關聯的 Git 標記 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--include_html_description` | 如果為true，則響應包含發佈描述的 HTML 呈現 Markdown |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release edit

編輯發佈信息


- **Usage**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 與發佈關聯的 Git 標記 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--name` | 發佈名稱 |
| `--description` | 發佈的描述。您可以使用 Markdown |
| `--milestones` | 要與發佈關聯的每個里程碑的標題 |
| `--released_at` | 發佈就緒的日期 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release rm

刪除倉庫發佈內容


- **Usage**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 與發佈關聯的 Git 標記 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--yes`, `-y` | 忽略刪除提示攔截 |


### x gl repo release attachment

發佈附件管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | 列出倉庫發佈附件鏈接 |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | 顯示發佈附件的詳細信息 |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | 創建倉庫發佈鏈接 |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | 編輯倉庫發佈附件鏈接信息 |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | 刪除倉庫發佈附件鏈接 |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | 上傳文件作為發行版本附件 |


### x gl repo release attachment ls

列出倉庫發佈附件鏈接


- **Usage**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | 與發佈關聯的 Git 標記 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release attachment info

顯示發佈附件的詳細信息


- **Usage**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏈接的 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | 與發佈關聯的 Git 標記 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release attachment create

創建倉庫發佈鏈接


- **Usage**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | 與發佈關聯的 Git 標記 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--name` | 鏈接的名稱。鏈接名稱在版本中必須是唯一的 |
| `--url` | 鏈接的 URL |
| `--filepath` | 直接資產鏈接的可選路徑 |
| `--link_type` | 鏈接的類型 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release attachment edit

編輯倉庫發佈附件鏈接信息


- **Usage**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏈接的 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | 與發佈關聯的 Git 標記 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--name` | 鏈接的名稱。鏈接名稱在版本中必須是唯一的 |
| `--url` | 鏈接的 URL |
| `--filepath` | 直接資產鏈接的可選路徑 |
| `--link_type` | 鏈接的類型 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo release attachment rm

刪除倉庫發佈附件鏈接


- **Usage**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏈接的 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--tag_name` | 與發佈關聯的 Git 標記 |
| `--yes`, `-y` | 忽略刪除提示攔截 |


### x gl repo release attachment upload

上傳文件作為發行版本附件


- **Examples**:

上傳 &lt;file_path&gt; 文件作為 &lt;owner/repo&gt; 項目中 &lt;tag&gt; 發行版本標籤的附件資源

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **Usage**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標上傳附件文件路徑 (stdin -) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--tag_name` &lt;tag&gt; | 版本關聯的 Git 標籤 |
| `--name` &lt;link_name&gt; | 附件鏈接的名稱 (默認: 文件名) |
| `--filepath` &lt;path&gt; | 資源鏈接路徑(默認: /文件名) |
| `--link_type` &lt;type&gt; | 鏈接類型 |
