---
url: /mod/wkp.md
---
# x wkp

用於搜索維基百科和獲取文章摘要

## Examples

示例: 在維基百科上搜索 'AI'

```sh
x wkp search AI
```

示例: 使用交互式 UI 搜索並查看結果

```sh
x wkp search AI --app
```

示例: 獲取 'OpenAI' 的文章摘要

```sh
x wkp extract OpenAI
```

示例: 搜索並顯示第一個結果的摘要

```sh
x wkp hop Python
```

示例: 獲取 'pythen' 的搜索建議

```sh
x wkp suggest pythen
```

示例: 使用 DDGo 在維基百科搜索 OpenAI

```sh
x wkp : OpenAI
```

示例: 用瀏覽器打開 Linux 詞條頁面

```sh
x wkp open Linux
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wkp extract](/mod/wkp/extract.md) | 獲取頁面的摘錄 |
| [x wkp search](/mod/wkp/search.md) | 根據標題搜索維基百科頁面 |
| [x wkp suggest](/mod/wkp/suggest.md) | 獲取用於查詢的維基百科搜索建議 |
| [x wkp hop](/mod/wkp/hop.md) | 搜索頁面標題並輸出第一個結果的摘錄 |
| [x wkp ddgo](/mod/wkp/ddgo.md) | 使用 DuckDuckGo 在維基百科中搜索相關信息 |
| [x wkp open](/mod/wkp/open.md) | 用默認瀏覽器打開搜索的維基百科頁面 |
| [x wkp init](/mod/wkp/init.md) | 使用交互模式初始化配置 |
| [x wkp --cur](/mod/wkp/--cur.md) | 當前會話默認值管理 |
| [x wkp --cfg](/mod/wkp/--cfg.md) | 配置管理，可管理代理、API 訪問端點配置 |
