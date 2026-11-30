---
url: /mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[快捷別名] 等同於 `x agent job run`，使用預定義 agent 配置運行任務


::: tip
快捷別名：`x agent run` 是 `x agent job run` 的快捷形式，兩者完全等價
:::

::: tip run vs exec 的區別：
- run: 需要 agent.md 配置文件，適合標準化、可複用的工作流
- exec: 直接描述需求，適合一次性、探索性的任務

run 支持 exec 的所有參數（--harness, --max-iterations 等）
:::

::: tip agent.md 文件格式示例：
```
# Role
You are a senior frontend developer.

# Rules
- Use TypeScript
- Follow React best practices
```

支持文件: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip 常用參數組合：
--yolo: 自動確認危險操作（如刪除文件）

--skill: 加載額外技能，如 `x agent run --skill python --skill docker ./agent.md "deploy"`

--goal: 覆蓋配置文件中的任務目標

--prompt: 追加系統提示詞
:::


## Examples

示例: 使用 agent.md 配置執行標準化任務

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

示例: yolo 模式自動部署（無需確認危險操作）

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

示例: 指定 job-id + 加載技能，方便後續追蹤狀態

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

示例: 限制迭代次數 + 調試模式，快速定位問題

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

示例: 指定 harness + 連續會話，長任務保持上下文

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## Usage

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | agent 配置文件或目錄路徑 |
| `#n` | 附加參數/描述文本 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--skill` |  | 加載額外技能（可多次使用） |
| `--job-dir` |  | 任務記錄目錄父路徑 |
| `--job-id` |  | 任務 ID（默認自動生成時間戳，如 260527_193035） |
| `--goal` |  | 覆蓋任務目標描述 |
| `--prompt` |  | 追加系統提示詞 |
| `--exp` |  | 注入歷史經驗教訓（影響 AI 決策） |
| `--harness` |  | 指定 AI 工具接口 |
| `--max-iterations` |  | 最大迭代次數（防止無限循環，默認 100） |
| `--inrow` |  | 連續無進展即停止的閾值（默認 2） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--continuous` | 連續會話模式（所有迭代共享同一 session，保留完整上下文） |
| `--debug` | 輸出調試日誌，查看每次迭代的內部請求 |
