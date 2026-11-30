---
url: /mod/se.md
---
# x se

搜索和瀏覽 Stack Exchange

## Examples

示例: 搜索 'how to use jq' 相關問題

```sh
x se search "how to use jq"
```

示例: 在 Ask Ubuntu 站點搜索 bash 相關問題

```sh
x se :au "bash loop"
```

示例: 在 Stack Overflow 搜索 python json 問題

```sh
x se :so "python json"
```

示例: 獲取 ID 為 75261408 的問題答案

```sh
x se question 75261408
```

示例: 交互式查看問題答案列表

```sh
x se question --app 75261408
```

示例: 獲取問題的所有答案

```sh
x se question --showall 75261408
```

示例: 獲取指定 ID 的答案內容

```sh
x se answer 75261409
```

示例: 列出所有支持的站點

```sh
x se site ls
```

示例: 查看 stackoverflow 站點域名

```sh
x se site domain stackoverflow
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x se search](/mod/se/search.md) | 搜索符合條件的問題 |
| [x se question](/mod/se/question.md) | 獲取問題的答案 |
| [x se answer](/mod/se/answer.md) | 獲取指定的答案 |
| [x se site](/mod/se/site.md) | 查看網站列表 |
| [x se ddgo](/mod/se/ddgo.md) | 使用 DuckDuckGo 在 Stack Exchange 中搜索相關信息 |
