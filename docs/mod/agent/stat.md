---
url: /mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[實驗性] 從 AI agent 會話日誌提取按 turn 粒度的成本與效率統計數據


::: tip ⚠️ 實驗性功能
命令名、子命令結構、輸出字段格式可能在後續版本變更，請勿用於生產腳本。

歡迎在 https://github.com/x-cmd/x-cmd 提 issue 反饋。
:::

::: tip stat 從 AI agent 會話日誌中提取按 turn 粒度的結構化統計數據，用於成本核算和效率評估。
一輪 turn = 從用户發送一條消息開始，到 AI 完成全部響應（含 tool call 循環）為止的完整過程。

每個 turn 提取 12 個字段：input/output/thinking/cache token 數、API 調用次數、人類等待時長、human_ratio、human_message（人類輸入文本，作為按任務類型聚合的語義錨點）等。
:::

::: tip 輸出格式按受眾選擇：
text   人類可讀：摘要 + 模型佔比 + 引用明細 + 異常 + 亮點（默認）

  brief  人類緊湊：一屏摘要 + 異常打標 + 趨勢，適合終端/聊天窗口快速掃

  tsv    給 AI agent：表頭 + 製表符分隔，逐 turn 全字段，喂 awk/Excel

  json   給 AI agent：JSON 數組，逐 turn 全字段，喂 jq/腳本
:::

::: tip 會話定位兩種方式（二選一）：
&lt;file&gt;          直接傳 JSONL 文件路徑

  --session-id    傳 session UUID，自動在 ~/.claude/projects/ 下查找

                  優先 cwd 對應的 project 目錄，找不到再全局掃描
:::

::: tip
成本估算單位為人民幣（CNY）。內置定價覆蓋 Claude / DeepSeek / GLM / MiniMax 主流模型。
:::

::: tip cross 子命令用於跨會話統計——一次解析多個 session 的 JSONL，輸出按 turn 粒度的數據流。
比 parse 多一列 session_id（溯源用），僅支持 tsv / json 格式，不支持人類可讀報告（text / brief）。

AI Agent 消費 tsv 後，按 human_message 做任務語義分類、再 awk 聚合。

session 選擇方式：--session-id id1,id2,...（指定多個）或 --all（全部，可配合 --since / --until / --project 過濾）。
:::

::: tip
pricing 子命令輸出內置模型定價表（CNY/百萬 token）。AI Agent 做跨會話費用計算時，先調 pricing 獲取價格，再結合 cross 的 token 數據算錢。
:::


## Examples

示例: 解析指定 session UUID 的 Claude Code 會話（人類可讀報告）

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

示例: 解析指定 JSONL 文件路徑

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

示例: 緊湊摘要，餵給 AI agent 當上下文

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

示例: 導出 TSV 給 Excel/awk 處理

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

示例: 顯示全部 turn（默認只顯示被異常/亮點引用的）

```sh
x agent stat parse claude --session-id <uuid> --all
```

示例: 跨會話統計——獲取近30天所有 turn 的 TSV 數據，AI Agent 按 human_message 分任務聚合

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

示例: 跨會話統計——指定多個 session UUID，JSON 輸出

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

示例: 跨會話統計——按項目過濾，awk 按模型聚合 token

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

示例: 輸出內置模型定價表（CNY/百萬token），供 AI Agent 計算費用

```sh
x agent stat pricing --format tsv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | 解析 AI agent 會話日誌，按 turn 提取統計數據 |
| [x agent stat cross](#x-agent-stat-cross) | 跨會話統計——解析多個 Claude Code 會話，串成帶 session_id 列的逐 turn 數據流，供 AI Agent 按 human_message 做任務級聚合分析 |
| [x agent stat pricing](#x-agent-stat-pricing) | 輸出內置模型定價表（CNY/百萬 token），供 AI Agent 計算跨會話費用時引用 |


### x agent stat parse

解析 AI agent 會話日誌，按 turn 提取統計數據


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | 解析 Claude Code 會話 JSONL 文件 |


### x agent stat parse claude

解析 Claude Code 會話 JSONL 文件


- **Examples**:

示例: 按 UUID 解析（最常用，自動定位文件）

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

示例: 按文件路徑解析

```sh
x agent stat parse claude ./session.jsonl
```

示例: 給 AI 看的緊湊摘要

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

示例: JSON 輸出 + jq 取每輪模型

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

示例: 增量解析（跳過前 1MB）

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

示例: 顯示全部 turn（含 housekeeping）

```sh
x agent stat parse claude --session-id <uuid> --all
```

示例: 輸出會分享/外發時，隱藏人類輸入（含代碼、密鑰等）

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **Usage**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Claude Code 會話 JSONL 文件路徑（與 --session-id 二選一） |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--session-id` |  | Claude Code 會話 UUID，自動在 ~/.claude/projects/ 下查找（與 &lt;file&gt; 二選一） |
| `--offset` |  | 字節偏移，用於增量解析（跳過已處理部分） |
| `--format` |  | 輸出格式 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | 明細表顯示全部 turn（含 housekeeping/未被引用的；默認僅顯示被異常或亮點引用的） |
| `--no-human-message` | 不輸出 human_message 字段（tsv 留空、json 為 null，列/字段結構不變）。分享或外發輸出時使用——人類輸入可能含代碼、密鑰、業務文本。 |


### x agent stat cross

跨會話統計——解析多個 Claude Code 會話，串成帶 session_id 列的逐 turn 數據流，供 AI Agent 按 human_message 做任務級聚合分析


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | 解析多個 Claude Code 會話 JSONL 文件，輸出帶 session_id 的逐 turn 統計數據。僅支持 tsv / json 格式（不含人類可讀報告），供 AI Agent 消費。 |


### x agent stat cross claude

解析多個 Claude Code 會話 JSONL 文件，輸出帶 session_id 的逐 turn 統計數據。僅支持 tsv / json 格式（不含人類可讀報告），供 AI Agent 消費。


- **Examples**:

示例: 近30天全部 turn 的 TSV，AI Agent 按 human_message 分任務聚合

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

示例: 指定多個 session 輸出 JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

示例: 按項目 + 時間過濾

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

示例: 外發時隱藏人類輸入

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **Usage**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--session-id` |  | 逗號分隔的會話 UUID 列表（與 --all 二選一） |
| `--since` |  | Unix 時間戳（秒），僅包含首條記錄時間 &gt;= 此值的會話（需配合 --all） |
| `--until` |  | Unix 時間戳（秒），僅包含首條記錄時間 &lt; 此值的會話（需配合 --all） |
| `--project` |  | 按項目目錄名精確過濾（需配合 --all）。目錄名即 ~/.claude/projects/ 下的子目錄名（工作路徑 / 替換為 -） |
| `--format` |  | 輸出格式（僅 tsv / json，不支持 text / brief） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | 包含 ~/.claude/projects/ 下所有會話（與 --session-id 二選一） |
| `--no-human-message` | 不輸出 human_message 字段（tsv 留空、json 為 null，列/字段結構不變）。分享或外發輸出時使用——人類輸入可能含代碼、密鑰、業務文本。 |


### x agent stat pricing

輸出內置模型定價表（CNY/百萬 token），供 AI Agent 計算跨會話費用時引用


- **Examples**:

示例: 輸出定價表 TSV，供 awk 或 AI Agent 引用

```sh
x agent stat pricing --format tsv
```

示例: 輸出定價表 JSON

```sh
x agent stat pricing --format json
```

- **Usage**:

```sh
x agent stat pricing [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--format` |  | 輸出格式 |
