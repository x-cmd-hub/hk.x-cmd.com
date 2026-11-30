---
url: /mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

定時任務管理（封裝 x cron）


::: tip 'x claw cron' 是 'x cron' 在 claw 模組下的封裝。
除 'add' 外，其他子命令均直接透傳到底層 'x cron'。

'add' 會對命令參數做基礎校驗：如非 'x claw agentrequest' 開頭會給出警告。

命名空間由系統內部管理，請勿嘗試覆蓋。
:::

::: tip
首次添加定時任務前，建議先確認用户時區，必要時使用 'x claw cron tz &lt;TZ&gt;' 子命令設置。
:::


## Examples

示例: 每天早上 9 點通過微信發送早報（消息包含 Goal/Tools/Steps/Output/Delivery）

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

示例: 設置時區為東八區（CST-8）

```sh
x claw cron tz CST-8
```

示例: 每天凌晨 2 點執行 Agent 生成的備份腳本

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

示例: 每天早上 8 點推送廣州白雲區天氣預報

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

示例: 刪除名為 morning-report 的任務

```sh
x claw cron rm --name "morning-report"
```

示例: 查看所有定時任務

```sh
x claw cron ls
```

示例: 測試表達式是否匹配當前時間

```sh
x claw cron match "0 9 * * *"
```

示例: 立即執行 morning-report 任務的命令

```sh
x claw cron exec --name "morning-report"
```

示例: 設置時區為上海

```sh
x claw cron tz Asia/Shanghai
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | 添加一個 cron 任務。第二個參數必須是可執行的命令字符串。 |
| [x claw cron rm](#x-claw-cron-rm) | 刪除指定任務 |
| [x claw cron ls](#x-claw-cron-ls) | 列出所有任務 |
| [x claw cron match](#x-claw-cron-match) | 測試指定時間是否匹配 cron 表達式 |
| [x claw cron run](#x-claw-cron-run) | 前台運行 cron 守護進程 |
| [x claw cron exec](#x-claw-cron-exec) | 直接執行指定任務的命令（忽略時間匹配，用於測試） |
| [x claw cron tz](#x-claw-cron-tz) | 設置或查看時區 |
| [x claw cron history](#x-claw-cron-history) | 查看任務的執行詳情（省略時間戳時顯示最近一次） |


### x claw cron add

添加一個 cron 任務。第二個參數必須是可執行的命令字符串。



::: tip 第二個參數（命令）必須是可執行字符串，不能用需要 TTY 的交互式命令。
若任務需通知用户或調用 AI Agent：使用 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;''。&lt;msg&gt; 會發送給一個沒有記憶的全新 Agent，因此必須在消息中明確包含：Goal、Tools、Steps、Output、Delivery。

若為純機械任務（無需 Agent/消息）：使用任意可執行命令，例如 'bash /path/to/agent-generated-backup.sh'。
:::

::: tip
首次添加定時任務前，建議先確認用户時區，必要時使用 'x claw cron tz &lt;TZ&gt;' 子命令設置。
:::


- **Examples**:

示例: 每天早上 9 點通過微信發送早報（消息包含 Goal/Tools/Steps/Output/Delivery）

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

示例: 每天凌晨 2 點執行 Agent 生成的備份腳本

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

示例: 每天早上 8 點推送廣州白雲區天氣預報

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

- **Usage**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | cron 時間表達式（如 '0 9 * * *'） |
| `#2` | 要執行的命令。通常應為 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"'，
用於啓動 AI Agent 並向用户發消息。如不需要 Agent/消息，也需是可執行的具體命令，不可是交互式命令。
 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` | 任務名稱（必須唯一） |
| `--desc` | 任務描述 |
| `--once` | 只執行一次，執行後自動刪除 |


### x claw cron rm

刪除指定任務


- **Examples**:

示例: 刪除名為 morning-report 的任務

```sh
x claw cron rm --name "morning-report"
```

- **Usage**:

```sh
x claw cron rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` | 任務名稱 |


### x claw cron ls

列出所有任務


- **Examples**:

示例: 查看所有定時任務

```sh
x claw cron ls
```

- **Usage**:

```sh
x claw cron ls
```

### x claw cron match

測試指定時間是否匹配 cron 表達式


- **Examples**:

示例: 測試表達式是否匹配當前時間

```sh
x claw cron match "0 9 * * *"
```

- **Usage**:

```sh
x claw cron match
```

### x claw cron run

前台運行 cron 守護進程


- **Examples**:

示例: 前台啓動定時任務守護進程

```sh
x claw cron run
```

- **Usage**:

```sh
x claw cron run
```

### x claw cron exec

直接執行指定任務的命令（忽略時間匹配，用於測試）


- **Examples**:

示例: 立即執行 morning-report 任務的命令

```sh
x claw cron exec --name "morning-report"
```

- **Usage**:

```sh
x claw cron exec [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` | 任務名稱 |


### x claw cron tz

設置或查看時區


- **Examples**:

示例: 設置時區為上海

```sh
x claw cron tz Asia/Shanghai
```

- **Usage**:

```sh
x claw cron tz
```

### x claw cron history

查看任務的執行詳情（省略時間戳時顯示最近一次）


- **Examples**:

示例: 查看 morning-report 任務的最近一次執行詳情

```sh
x claw cron history morning-report
```

示例: 查看 morning-report 任務指定時間戳的執行詳情

```sh
x claw cron history morning-report 1752300000
```

- **Usage**:

```sh
x claw cron history <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 任務名稱 |
| `#2` | 執行時間戳（unix epoch），省略則顯示最近一次 |
