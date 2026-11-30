---
url: /mod/skill.md
---
# x skill

管理 Agent Skills，增強 LLM 任務執行能力。



Skills 是可複用的能力擴展，用於增強 LLM 在特定任務上的表現。

本模組支持瀏覽、添加、移除和管理多種 AI agent 的 skills。


::: tip 快速開始：
1. 運行 'x skill lr' 查看所有可用 skills
2. 運行 'x skill ls' 查看當前項目已激活的 skills
3. 運行 'x skill suggest' 獲取 AI 推薦的 skills
:::

::: tip Skill 來源前綴：
- clawhub/*        — Clawhub 平台
- x-mod/*          — x-cmd 內置模組
- &lt;author&gt;/&lt;name&gt;  — awesome 列表，自動緩存（如 anthropics/pptx）
- GitHub URL       — 從倉庫直接安裝
:::

::: tip x-mod/* 代表 x-cmd 內置模組。使用 'x &lt;mod&gt; --help' 獲取文檔。
跨會話保留在 AGENTS.md 中備註即可。
:::

::: tip Agent skill 目錄（指定 --agent 時）：
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     其他   → .agents/skills/

不指定 --agent 時，默認同時安裝到 .agents/skills/ 和 .claude/skills/。

全局作用域：~/.&lt;agent&gt;/skills/    使用 --skill-dir 可覆蓋。
:::


## Examples

示例: 列出所有可用 skills

```sh
x skill lr
```

示例: 列出當前項目已激活的 skills

```sh
x skill ls
```

示例: 自動應用 AI 推薦的 skills

```sh
x skill suggest --auto
```

示例: 添加 pptx skill

```sh
x skill add anthropics/pptx
```

示例: 僅為 claude-code agent 添加 pptx skill

```sh
x skill add anthropics/pptx --agent claude
```

示例: 從 GitHub 倉庫添加多個 skills

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

示例: 從當前項目移除 skill-creator skill

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x skill ls-remote](/mod/skill/ls-remote.md) | 列出所有可用 skills（從遠程倉庫） |
| [x skill ls](/mod/skill/ls.md) | 列出當前項目已激活的 skills |
| [x skill info](/mod/skill/info.md) | 顯示指定 skill 的索引信息 |
| [x skill cat](/mod/skill/cat.md) | 顯示指定 skill 的完整內容 |
| [x skill which](/mod/skill/which.md) | 顯示指定 skill 的文件路徑 |
| [x skill update](/mod/skill/update.md) | 更新 skill 數據索引 |
| [x skill suggest](/mod/skill/suggest.md) | 根據項目上下文推薦合適的 skills |
| [x skill dir](/mod/skill/dir.md) | 總結、列出指定的 Skill 目錄 |
| [x skill add](/mod/skill/add.md) | 添加 skill 到當前項目（默認安裝到 .agents/skills/ 和 .claude/skills/） |
| [x skill rm](/mod/skill/rm.md) | 從當前項目移除 skill |
