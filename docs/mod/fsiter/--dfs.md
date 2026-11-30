---
url: /mod/fsiter/--dfs.md
---
# x fsiter --dfs

深度優先搜索遍歷目錄樹

## Usage

```sh
x fsiter --dfs <#1> <#2> <#3> <#4>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 起始目錄路徑 |
| `#2` | 起始深度（默認 0，即當前層級） |
| `#3` | 從起始深度算起的最大深度（默認 0 = 僅直接子項） |
| `#4` | 對每個項目執行的回調命令 |
