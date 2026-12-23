---
url: /mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

將 x-cmd 集成到 Claude、Codex、Cursor、Kimi 等 AI 工具中，提供統一的 AI 任務管理接口。



支持兩種工作模式：
1. request - 單次快速調用，適合簡單問答
2. job - 長期任務迭代執行，自動規劃、執行、直到完成


::: tip
首次使用建議先運行 `x agent setup` 完成初始化，再運行 `x agent --cfg zero_harness=claude` 設置默認 AI 工具
:::

::: tip 快速開始：
1. `x agent request "解釋這段代碼"` —— 單次問答
2. `x agent run "添加單元測試"` —— 自動迭代完成任務
3. `x agent run ./agent.md "修復 bug"` —— 使用預定義配置運行
:::

::: tip Harness 是 AI 工具的調用接口。常用選項：
- claude —— Claude Code（功能最全面，推薦）
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + DeepSeek model
- kimi-cli —— Kimi 命令列工具
- gemini-cli —— Google Gemini
- opencode —— 開源多模型工具

完整列表見 `x agent --cfg` 提示
:::

::: tip job 任務數據默認保存在 `~/.x-cmd/data/agent/job/` 下，每個任務一個目錄（以時間戳命名）
使用 `--job-id` 可以跨命令引用同一任務，例如：



`x agent run --job-id mytask ./agent.md "do it"` 然後 `x agent job status --job-id mytask`
:::

::: tip `tdown` 是 `teardown` 的簡寫，表示拆卸 / 拆除配置。
它做的事情與 setup 相反：撤銷 setup 寫入的 x-cmd 提示詞與 skill0 軟鏈。
:::

::: tip claude-code 需要 2.1.41+ 才支持 `claude auth` 子命令
升級命令：`x env use claude-code` 或 `npm install -g @anthropic-ai/claude-code`
:::


## Examples

示例: 初始化並選擇默認 AI 工具

```sh
x agent init
```

示例: 首次配置 AI 工具

```sh
x agent setup
```

示例: 設置 Claude 為默認工具

```sh
x agent --cfg zero_harness=claude
```

示例: 單次 AI 問答

```sh
x agent request "Explain this code"
```

示例: 創建並執行長期任務

```sh
x agent run "Add unit tests"
```

示例: 使用配置運行標準化任務

```sh
x agent run ./agent.md "Fix the bug"
```

示例: 在 workspace 中啓動交互式 AI 對話

```sh
x agent chat --workspace ./myproject
```

示例: 查看任務狀態（YAML 格式）

```sh
x agent job status --job-id mytask --yml
```

示例: 解析 Claude Code 會話日誌，提取每輪成本與效率數據

```sh
x agent stat parse claude --session-id <uuid>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent init](/mod/agent/init.md) | 初始化 agent 配置，交互式選擇並設置默認 AI 工具 |
| [x agent setup](/mod/agent/setup.md) | 一鍵配置所有主流 AI 工具，自動安裝 x-cmd 提示詞和技能 |
| [x agent tdown](/mod/agent/tdown.md) | 拆卸 (teardown) setup 配置，移除 x-cmd 提示詞和 skill0 軟鏈 |
| [x agent unify](/mod/agent/unify.md) | 合併分散的 AI 工具配置到統一的 ~/AGENTS.md |
| [x agent request](/mod/agent/request.md) | 單次非交互式執行 AI 簡單任務，發送提示詞後自動運行命令/修改文件並退出 |
| [x agent chat](/mod/agent/chat.md) | 啓動交互式 AI 對話，支持會話複用和 workspace 綁定 |
| [x agent --cfg](/mod/agent/--cfg.md) | 持久化配置（寫入文件，跨 shell 會話生效） |
| [x agent --cur](/mod/agent/--cur.md) | 臨時配置（僅當前 shell 會話生效，不寫入文件） |
| [x agent run](/mod/agent/run.md) | [快捷別名] 等同於 `x agent job run`，使用預定義 agent 配置運行任務 |
| [x agent isready](/mod/agent/isready.md) | 檢查 agent 是否已完成初始化配置 |
| [x agent job](/mod/agent/job.md) | 管理長期迭代任務（創建、執行、監控、停止） |
| [x agent stat](/mod/agent/stat.md) | [實驗性] 從 AI agent 會話日誌提取按 turn 粒度的成本與效率統計數據 |
| [x agent classify](/mod/agent/classify.md) | 使用 LLM 將內容自動分類到預定義的類別（--category 定義候選類別，參數 `-` 讀取 stdin） |
