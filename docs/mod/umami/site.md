---
url: /mod/umami/site.md
---
# x umami site

進行管理和統計網站的操作

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | 列出所有跟蹤的網站 |
| [x umami site create](#x-umami-site-create) | 創建網站 |
| [x umami site active](#x-umami-site-active) | 獲取網站上的活躍用户數 |
| [x umami site event](#x-umami-site-event) | 獲取給定時間範圍內的事件 |
| [x umami site pv](#x-umami-site-pv) | 獲取給定時間範圍內的瀏覽量 |
| [x umami site stats](#x-umami-site-stats) | 獲取彙總的網站統計數據 |
| [x umami site metric](#x-umami-site-metric) | 獲取給定時間範圍內的指標 |
| [x umami site reset](#x-umami-site-reset) | 通過刪除與網站相關的所有數據來重置網站 |


### x umami site ls

列出所有跟蹤的網站


- **Examples**:

列出網站（默認交互表格）

```sh
x umami site ls
```

CSV格式

```sh
x umami site ls --csv
```

TSV格式

```sh
x umami site ls --tsv
```

JSON格式

```sh
x umami site ls --json
```

- **Usage**:

```sh
x umami site ls
```

### x umami site create

創建網站


- **Examples**:

創建網站

```sh
x umami site create mysite example.com
```

在團隊下創建網站

```sh
x umami site create mysite example.com --teamId <team-id>
```

創建網站並設置分享 ID

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **Usage**:

```sh
x umami site create <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Umami 中的網站名稱 |
| `#2` | 被跟蹤網站的完整域名 |


### x umami site active

獲取網站上的活躍用户數


- **Examples**:

獲取網站活躍用户數（默認交互表格）

```sh
x umami site active x-cmd
```

獲取活躍用户數（原始數據）

```sh
x umami site active x-cmd --raw
```

獲取活躍用户數（JSON格式）

```sh
x umami site active x-cmd --json
```

通過 ID 獲取活躍用户

```sh
x umami site active .id=abc123
```

- **Usage**:

```sh
x umami site active <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |


### x umami site event

獲取給定時間範圍內的事件


- **Examples**:

獲取網站事件列表（默認交互表格）

```sh
x umami site event x-cmd
```

獲取網站事件列表（原始數據）

```sh
x umami site event x-cmd --raw
```

獲取網站事件列表（JSON格式）

```sh
x umami site event x-cmd --json
```

按天查看事件

```sh
x umami site event x-cmd --unit day
```

指定時間範圍查看事件

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

指定時區查看事件

```sh
x umami site event x-cmd --timezone America/New_York
```

- **Usage**:

```sh
x umami site event <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |


### x umami site pv

獲取給定時間範圍內的瀏覽量


- **Examples**:

獲取頁面瀏覽量（默認交互表格）

```sh
x umami site pv x-cmd
```

獲取頁面瀏覽量（原始數據）

```sh
x umami site pv x-cmd --raw
```

獲取頁面瀏覽量（JSON格式）

```sh
x umami site pv x-cmd --json
```

按天查看瀏覽量

```sh
x umami site pv x-cmd --unit day
```

按月查看瀏覽量

```sh
x umami site pv x-cmd --unit month
```

指定時間範圍查看瀏覽量

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

指定時區查看瀏覽量

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **Usage**:

```sh
x umami site pv <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |


### x umami site stats

獲取彙總的網站統計數據


- **Examples**:

獲取網站統計（默認交互表格）

```sh
x umami site stat x-cmd
```

獲取原始格式輸出

```sh
x umami site stat x-cmd --raw
```

以 JSON 格式獲取統計

```sh
x umami site stat x-cmd --json
```

按國家篩選統計

```sh
x umami site stat x-cmd --country CN
```

按操作系統篩選統計

```sh
x umami site stat x-cmd --os linux
```

- **Usage**:

```sh
x umami site stats <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |


### x umami site metric

獲取給定時間範圍內的指標


- **Examples**:

獲取 URL 訪問排行（默認交互表格）

```sh
x umami site metric x-cmd --type url
```

獲取 URL 訪問排行（原始數據）

```sh
x umami site metric x-cmd --type url --raw
```

獲取國家分佈

```sh
x umami site metric x-cmd --type country
```

獲取瀏覽器統計

```sh
x umami site metric x-cmd --type browser
```

獲取操作系統統計

```sh
x umami site metric x-cmd --type os
```

獲取設備統計

```sh
x umami site metric x-cmd --type device
```

獲取來源統計

```sh
x umami site metric x-cmd --type referrer
```

獲取事件統計

```sh
x umami site metric x-cmd --type event
```

獲取前 10 個 URL

```sh
x umami site metric x-cmd --type url --limit 10
```

指定時間範圍獲取國家分佈

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **Usage**:

```sh
x umami site metric <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |


### x umami site reset

通過刪除與網站相關的所有數據來重置網站


- **Examples**:

重置網站（刪除所有數據）

```sh
x umami site reset x-cmd
```

通過 ID 重置網站

```sh
x umami site reset .id=abc123
```

- **Usage**:

```sh
x umami site reset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |
