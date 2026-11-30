---
url: /mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

管理長期迭代任務（創建、執行、監控、停止）


::: tip job 工作流詳解：
1. run 創建任務，AI 自動生成執行計劃並迭代執行
2. 每次迭代 AI 執行一個子任務，更新進度
3. 當所有子任務完成或達到 max-iterations 時停止，生成 DONE.md
4. 可隨時用 status 查看進度，用 stop 強制終止



init、iter、exec 均為內部實現，用户統一通過 run 創建任務。
:::

::: tip job-id 使用技巧：
- 自定義 ID：`x agent run --job-id fix-bug-123 "Fix login"`
- 跨命令追蹤：`run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- 默認 ID：時間戳格式，如 260527_193035
:::

::: tip 輸出格式選擇：
- 默認（tty）: 交互式表格，可點選操作
- --tsv: 製表符分隔，適合命令列過濾 `x agent job ls --active | grep error`
- --yml: YAML 結構化，適合 AI 解析和腳本處理
- --csv: 逗號分隔，兼容 Excel 等工具
:::


## Examples

示例: 創建並執行任務，自動迭代直到完成

```sh
x agent run "Refactor authentication module"
```

示例: 指定 job-id + 迭代上限，方便追蹤

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

示例: YAML 格式列出活躍任務（AI 可解析）

```sh
x agent job ls --yml --active
```

示例: 查看指定任務的完整狀態（YAML，包含文件列表和運行狀態）

```sh
x agent job status --job-id auth-fix --yml
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | 列出所有任務，支持多種格式和過濾 |
| [x agent job status](#x-agent-job-status) | 查看單個任務的詳細狀態（進度、迭代、文件、運行狀態）。

tty 下帶顏色高亮，--yml 下輸出純結構化數據。 |
| [x agent job run](#x-agent-job-run) | 使用預定義 agent 配置運行任務，自動構建提示詞並執行。 |
| [x agent job stop](#x-agent-job-stop) | 停止指定任務的後台進程（任務狀態會被保留） |
| [x agent job retry](#x-agent-job-retry) | 重新執行一個已存在的任務，保留描述和配置，清除舊執行狀態 |
| [x agent job rm](#x-agent-job-rm) | 刪除指定的任務目錄（運行中的任務需先 stop） |


### x agent job ls

列出所有任務，支持多種格式和過濾


- **Examples**:

示例: 終端下進入交互選擇，非終端輸出 TSV

```sh
x agent job ls
```

示例: YAML 格式列出活躍任務（AI 可讀）

```sh
x agent job ls --active --yml
```

示例: CSV 導出已完成任務

```sh
x agent job ls --completed --csv > done.csv
```

示例: YAML 格式列出失敗任務

```sh
x agent job ls --failed --yml
```

示例: 查看自定義目錄下的任務

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **Usage**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-dir` |  | 指定任務父目錄（默認 ~/.x-cmd/data/agent/job/） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--active` | 只顯示活躍任務（有 PLAN.md 但無 DONE.md） |
| `--completed` | 只顯示已完成任務（有 DONE.md） |
| `--failed` | 只顯示失敗任務（存在 ERROR.md 或退出碼非 0） |
| `--csv` | CSV 格式（適合導入 Excel） |
| `--tsv` | TSV 格式（默認非終端輸出，適合管道處理） |
| `--yml` | YAML 格式（結構化，適合 AI 解析和腳本處理） |
| `--app` | 交互式應用模式（終端下默認，可點選查看/刪除） |


### x agent job status

查看單個任務的詳細狀態（進度、迭代、文件、運行狀態）。

tty 下帶顏色高亮，--yml 下輸出純結構化數據。



::: tip status 輸出字段説明：
- job/jobdir: 任務 ID 和完整目錄路徑
- status: 任務狀態（active/completed/failed/interrupted/unknown）
- running: 後台進程是否存活（通過 worker isalive 檢測）
- progress: 完成百分比和 TODO 進度
- iteration: 當前迭代 / 最大迭代
- ai: AI 狀態、工作類型、退出信號、建議
- stats: 修改文件數、測試狀態、響應數
- time: 創建和更新時間
- core_files: 核心文件列表（AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md 等）
- response_files: 歷次迭代的響應文件列表

--yml 穩定字段: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description status 取值: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **Examples**:

示例: 查看最近任務的狀態（彩色）

```sh
x agent job status
```

示例: 指定 job-id，YAML 格式輸出（AI 可解析）

```sh
x agent job status --job-id mytask --yml
```

示例: 通過目錄路徑查看

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

示例: 獲取狀態並通過 AI 總結

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

示例: LLM 優化格式輸出（含閲讀指南和 DONE.md 內容）

```sh
x agent job status --llms
```

- **Usage**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 任務目錄路徑（位置參數，與 --job-dir 二選一） |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-dir` |  | 指定任務目錄路徑 |
| `--job-id` |  | 指定任務 ID（最便捷，無需知道完整路徑） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 強制純 YAML 輸出（無顏色，結構化，適合 AI 解析） |
| `--llms` | LLM 優化輸出（前置閲讀指南 + YAML 數據 + 自動嵌入 DONE.md 內容） |


### x agent job run

使用預定義 agent 配置運行任務，自動構建提示詞並執行。



::: tip 快捷別名：`x agent run` 等同於 `x agent job run`
完整參數和用例請參見 `x agent run --help`
:::


- **Usage**:

```sh
x agent job run
```

### x agent job stop

停止指定任務的後台進程（任務狀態會被保留）


- **Examples**:

示例: 停止指定任務

```sh
x agent job stop --job-id job-260527_193035
```

示例: 停止第一個運行中的任務

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **Usage**:

```sh
x agent job stop [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-id` |  | 要停止的任務 ID |


### x agent job retry

重新執行一個已存在的任務，保留描述和配置，清除舊執行狀態


- **Examples**:

示例: 重新執行已有任務 my-task

```sh
x agent job retry --job-id my-task
```

示例: 保留原 PLAN.md 重新執行

```sh
x agent job retry --job-id my-task --keep-plan
```

- **Usage**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-id` |  | 要重新執行的任務 ID（必須已存在） |
| `--job-dir` |  | 指定任務父目錄 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--keep-plan` | 保留現有 PLAN.md，不重新生成 |
| `--max-iterations` | 重新執行時的最大迭代次數 |
| `--harness` | 指定 AI harness |


### x agent job rm

刪除指定的任務目錄（運行中的任務需先 stop）


- **Examples**:

示例: 刪除任務 my-task

```sh
x agent job rm --job-id my-task
```

- **Usage**:

```sh
x agent job rm [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-id` |  | 要刪除的任務 ID |
| `--job-dir` |  | 指定任務父目錄 |
