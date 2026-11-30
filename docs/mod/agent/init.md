---
url: /mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

初始化 agent 配置，交互式選擇並設置默認 AI 工具


::: tip x agent init 是做什麼的？
它幫你選擇並配置默認的 AI 工具（例如 Claude Code、Codex、Kimi CLI）。

通常只需要運行一次；之後可以用 `x agent --cfg` 查看或修改默認工具。

注意：init 不等於 setup。
- init：選擇默認 AI 工具，檢查登錄 / API key 狀態。
- setup：把 x-cmd 的提示詞和技能安裝到 AI 工具目錄裏。

建議先運行 `x agent init`，再運行 `x agent setup`。

想臨時切換工具而不改默認配置？用 `x agent --cur set zero_harness=<工具名>`。
:::

::: tip 支持的 AI 工具：
- claude / claude-* — Claude Code 及其各平台變體
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + DeepSeek model
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — 開源多模型工具
- kimi-cli — Kimi 命令列工具
:::


## Examples

示例: 初始化配置，交互式選擇默認 AI 工具（最小化模式）

```sh
x agent init
```

示例: 完整配置模式，顯示所有支持的 AI 工具

```sh
x agent init --full
```

## Usage

```sh
x agent init
```