---
url: /mod/ddgo.md
---
# x ddgo

互聯網搜索引擎 DuckDuckGo 的 CLI 工具

## Examples

示例: 搜索 bash 相關信息

```sh
x ddgo bash
```

示例: 獲取前 10 條 bash 搜索結果

```sh
x ddgo --top 10 bash
```

示例: 使用 AI 總結 bash 搜索結果

```sh
x ddgo --ai bash
```

示例: 搜索 x-cmd.com 中 jq 內容並輸出 JSON

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

示例: 獲取 5 條 python tutorial 結果

```sh
x ddgo dump --top 5 python tutorial
```

示例: 使用交互式 UI 查看搜索結果

```sh
x ddgo dump --app linux commands
```
## 介紹

ddgo 模組是互聯網搜索引擎 DuckDuckGo 的 Cli 工具

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ddgo dump](/mod/ddgo/dump.md) | 搜索並查看內容 |
| [x ddgo --ai](/mod/ddgo/--ai.md) | 使用 AI 選出最相關的答案， 並總結對應的內容 |
| [x ddgo init](/mod/ddgo/init.md) | 使用交互模式初始化代理配置 |
| [x ddgo --cfg](/mod/ddgo/--cfg.md) | 配置 proxy 代理 |
