---
url: /mod/skill/suggest.md
---
# x skill suggest

根據項目上下文推薦合適的 skills


::: tip 讀取項目上下文文件 → 獲取已啓用 skill 列表 →
獲取全部可用 skill 列表 → AI 推薦匹配的 skill。

需要對應 agent 已安裝。
:::


## Usage

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--agent` |  | 指定 AI Agent 類型 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--app` | 交互式選擇並應用 |
| `--print` | 僅打印推薦列表 |
| `--auto` | 自動應用所有推薦 |
| `--fit` | 獲取當前 Agent 的配置文件路徑 |
