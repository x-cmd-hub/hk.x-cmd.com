---
url: /mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

拆卸 (teardown) setup 配置，移除 x-cmd 提示詞和 skill0 軟鏈


::: info tdown 是 teardown 的簡寫，意思是拆卸 / 拆除配置，它會撤銷 setup 所做的配置：
1. 從 ~/.agents/AGENTS.md、~/CLAUDE.md、~/.codex/AGENTS.md、~/.gemini/GEMINI.md、~/.config/opencode/AGENTS.md 中移除 x-cmd 提示詞
2. 刪除 ~/.agents、~/.claude、~/.codex、~/.config/opencode、~/.openclaw 下的 skills/skill0 軟鏈
3. 如果 skills 目錄為空，則一併刪除

空 markdown 文件會保留；unify 產生的 ~/AGENTS.md 及符號鏈接不會受影響。
:::


## Examples

示例: 拆卸 x-cmd agent 配置（teardown）

```sh
x agent tdown
```

## Usage

```sh
x agent tdown
```