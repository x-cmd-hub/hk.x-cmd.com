---
url: /mod/feishu/listen.md
---
# x feishu listen

長輪詢監聽飛書消息


::: tip 監聽模式有兩種：
1. --admin — 單聊模式（默認），監聽機器人創建者與機器人之間的單聊
2. --group — 羣聊模式，不指定 chat_id 則自動獲取所有羣列表並監聽每個羣
:::

::: tip 輸出方式有兩種：
1. --fp — 將接收到的消息保存到數據文件（默認路徑 ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv）
2. --json — 以 JSON 格式輸出消息到標準輸出
:::


## Examples

啓動長輪詢監聽飛書消息（單聊模式）

```sh
x feishu listen
```

以單聊模式監聽

```sh
x feishu listen --admin
```

以羣聊模式監聽所有羣的消息

```sh
x feishu listen --group
```

以羣聊模式監聽指定羣的消息

```sh
x feishu listen --group <chat_id>
```

啓動監聽並保存消息到數據文件

```sh
x feishu listen --fp
```

以 JSON 格式輸出消息

```sh
x feishu listen --json
```

## Usage

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | 以羣聊模式監聽，不提供 chat_id 則自動獲取所有羣列表並監聽每個羣 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | 以單聊模式監聽 |
| `--fp` | 將接收到的消息保存到數據文件 |
| `--json` | 以 JSON 格式輸出消息 |
