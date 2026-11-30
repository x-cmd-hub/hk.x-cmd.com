---
url: /mod/gl/repo-tag.md
---
# x gl repo tag

倉庫標記管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | 列出倉庫標記 |
| [x gl repo tag info](#x-gl-repo-tag-info) | 顯示倉庫標記信息 |
| [x gl repo tag create](#x-gl-repo-tag-create) | 創建倉庫標記 |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | 刪除倉庫標記 |


### x gl repo tag ls

列出倉庫標記


- **Usage**:

```sh
x gl repo tag ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--order_by` | 返回按名稱或更新字段排序的標記。默認值已更新 |
| `--sort` | 返回按 asc(升序) 或 desc(降序) 排序的標記。默認值為 desc(降序) |
| `--include_html_description` | 返回與搜索條件匹配的標記列表 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo tag info

顯示倉庫標記信息


- **Usage**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標記的名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo tag create

創建倉庫標記


- **Usage**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標記的名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--ref` | 使用提交 SHA、另一個標籤名稱或分支名稱創建標記 |
| `--message` | 創建帶批註的標記 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo tag rm

刪除倉庫標記


- **Usage**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標記的名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--yes`, `-y` | 忽略刪除提示攔截 |
