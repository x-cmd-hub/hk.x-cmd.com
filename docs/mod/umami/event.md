---
url: /mod/umami/event.md
---
# x umami event

獲取 event 數據

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | 獲取給定時間範圍內的網站事件和字段關鍵記錄計數 |
| [x umami event field](#x-umami-event-field) | 獲取給定時間範圍內的網站字段鍵和值記錄計數 |
| [x umami event stat](#x-umami-event-stat) | 獲取給定時間範圍內彙總的網站事件、字段和記錄 |


### x umami event ls

獲取給定時間範圍內的網站事件和字段關鍵記錄計數


- **Examples**:

獲取事件列表（默認交互表格）

```sh
x umami event ls x-cmd
```

以 CSV 格式獲取事件

```sh
x umami event ls x-cmd --csv
```

以 JSON 格式獲取事件

```sh
x umami event ls x-cmd --raw
```

指定時間範圍獲取事件

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

篩選特定事件

```sh
x umami event ls x-cmd --event pageview
```

- **Usage**:

```sh
x umami event ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |


### x umami event field

獲取給定時間範圍內的網站字段鍵和值記錄計數


- **Examples**:

獲取事件字段統計（默認交互表格）

```sh
x umami event field x-cmd
```

以 CSV 格式獲取字段統計

```sh
x umami event field x-cmd --csv
```

以 JSON 格式獲取字段統計

```sh
x umami event field x-cmd --raw
```

指定時間範圍獲取字段統計

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **Usage**:

```sh
x umami event field <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |


### x umami event stat

獲取給定時間範圍內彙總的網站事件、字段和記錄


- **Examples**:

獲取事件彙總統計

```sh
x umami event stat x-cmd
```

以 JSON 格式獲取彙總統計

```sh
x umami event stat x-cmd --json
```

指定時間範圍獲取彙總統計

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **Usage**:

```sh
x umami event stat <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |
