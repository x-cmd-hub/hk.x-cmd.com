---
url: /mod/mankier.md
---
# x mankier

通過 ManKier API 實現的搜索和瀏覽 ManKier 手冊頁的命令列客户端工具，關於 ManKier，請訪問 https://www.mankier.com/about

## Examples

示例: 解釋 tar 命令及其選項的含義

```sh
x mankier explain "tar -czvf"
```

示例: 解釋 jq -cr 命令選項

```sh
x mankier explain jq -cr
```

示例: 搜索以 'ls' 開頭的手冊頁

```sh
x mankier query ls
```

示例: 使用交互式 UI 搜索 regex 相關手冊

```sh
x mankier query --app regex
```

示例: 獲取 jq.1 的詳細手冊頁內容

```sh
x mankier page jq.1
```

示例: 使用 DDGo 在 ManKier 網站搜索 nvme

```sh
x mankier : nvme
```

示例: 獲取 tar 手冊 NAME 部分的內容

```sh
x mankier section NAME tar
```

示例: 獲取 tar 手冊的所有相關鏈接

```sh
x mankier ref tar
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mankier explain](/mod/mankier/explain.md) | 解釋 shell 命令 |
| [x mankier query](/mod/mankier/query.md) | 搜索手冊頁 |
| [x mankier page](/mod/mankier/page.md) | 獲取指定手冊頁的詳細信息 |
| [x mankier section](/mod/mankier/section.md) | 獲取手冊頁中指定部分的內容 |
| [x mankier ref](/mod/mankier/ref.md) | 獲取所有指向和來自手冊頁的連接 |
| [x mankier ddgo](/mod/mankier/ddgo.md) | 使用 DuckDuckGo 在 ManKier 網站搜索相關信息 |
