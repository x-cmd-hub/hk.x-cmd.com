---
url: /mod/agent/setup.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> setup

一鍵配置所有主流 AI 工具，自動安裝 x-cmd 提示詞和技能


::: info setup 會完成以下配置：
1. 創建 ~/AGENTS.md（如果不存在），注入 x-cmd 使用提示詞
2. 安裝 skills 到 ~/.agents、~/.claude、~/.codex、~/.gemini、~/.config/opencode
3. 配置各 AI 工具讀取 ~/AGENTS.md

運行一次即可，後續更新用 `x agent unify`
:::


## Examples

示例: 首次配置，自動設置所有 AI 工具

```sh
x agent setup
```

## Usage

```sh
x agent setup
```