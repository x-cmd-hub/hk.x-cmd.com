---
url: /mod/gl/repo-label.md
---
# x gl repo label

倉庫標籤管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | 列出倉庫的標籤 |
| [x gl repo label create](#x-gl-repo-label-create) | 創建倉庫的標籤 |
| [x gl repo label get](#x-gl-repo-label-get) | 獲取單個標籤 |
| [x gl repo label rm](#x-gl-repo-label-rm) | 刪除標籤 |


### x gl repo label ls

列出倉庫的標籤


- **Usage**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--with_counts` |  | 是否包括髮出和合並請求計數 |
| `--include_ancestor_groups` |  | 返回與搜索條件匹配的標籤列表 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--search` | 用於篩選標籤的關鍵字 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo label create

創建倉庫的標籤


- **Usage**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤的名稱 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--color` | 以 6 位十六進制表示法給出的標籤顏色，帶有前導 # 符號 |
| `--description` | 標籤的説明 |
| `--priority` | 標籤的優先級。必須大於或等於零或 null 才能刪除優先級 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo label get

獲取單個標籤


- **Usage**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | 返回與搜索條件匹配的標籤列表 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--label_id` | 項目標籤的 ID 或標題 |
| `--json`, `-j` | 以 JSON 格式輸出獲取數據 |


### x gl repo label rm

刪除標籤


- **Usage**:

```sh
x gl repo label rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所屬空間地址&gt;/&lt;倉庫地址&gt; 或 .id=&lt;倉庫_id&gt; |
| `--label_id` | 項目標籤的 ID 或標題 |
| `--yes`, `-y` | 忽略刪除提示攔截 |
