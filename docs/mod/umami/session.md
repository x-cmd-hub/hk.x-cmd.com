---
url: /mod/umami/session.md
---
# x umami session

會話相關操作

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | 獲取網站會話統計（訪客數、會話數等） |


### x umami session stat

獲取網站會話統計（訪客數、會話數等）


- **Examples**:

獲取會話統計（默認交互表格）

```sh
x umami session stat x-cmd
```

以 JSON 格式獲取會話統計

```sh
x umami session stat x-cmd --json
```

指定時間範圍獲取會話統計

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

按國家篩選會話統計

```sh
x umami session stat x-cmd --country CN
```

按操作系統篩選會話統計

```sh
x umami session stat x-cmd --os linux
```

按瀏覽器篩選會話統計

```sh
x umami session stat x-cmd --browser chrome
```

按設備類型篩選會話統計

```sh
x umami session stat x-cmd --device mobile
```

按 URL 篩選會話統計

```sh
x umami session stat x-cmd --url /page
```

按來源篩選會話統計

```sh
x umami session stat x-cmd --referrer google.com
```

- **Usage**:

```sh
x umami session stat <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 網站名稱 或 .id=&lt;websiteId&gt; |
