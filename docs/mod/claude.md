---
url: /mod/claude.md
---
# x claude

claude-code 是由 Anthropic 團隊開發的終端 AI 編程代理，集成 Claude Opus 或 Sonnet 模型，可讀取本地代碼庫、生成補丁、執行命令、運行測試，並自動創建 Git 提交與 PR。

它具備對大型代碼庫的語義搜索能力，支持子代理任務拆分，並通過自然語言指令協助完成日常開發工作，提升效率。

項目地址：https://github.com/anthropics/claude-code


::: tip x-cmd 提供了多種方式來使用第三方模型運行 claude-code：
- 即調即用：使用 `x claude mm`（MiniMax）、`x claude glm`（智譜）、`x claude or`（OpenRouter）等命令，從對應模組獲取 API Key 直接運行 claude-code
- 全局配置：使用 `x claude use glm` 將配置寫入 ~/.claude/settings.json，之後直接運行 `claude` 命令就會使用該模型
- 項目配置：使用 `x claude use --project glm` 將配置寫入當前項目的 .claude/settings.local.json，僅影響當前項目
:::


## Examples

使用 Claude Code

```sh
x claude
```

啓動 FZF App，以交互方式瀏覽和管理本地會話

```sh
x claude sess
```

移除 Claude Code 在每次提交時自動添加的 Co-Author 簽名

```sh
x claude attribution rm
```

設定 Claude Code 狀態欄使用 el 主題（默認主題）

```sh
x claude stl setup
```

統計最近 7 天的 token 使用情況和成本

```sh
x claude usage
```

啓動 claude-code 並接入 DeepSeek V4 模型

```sh
x claude ds
```

配置 claude-code 使用 MiniMax Coding Plan

```sh
x claude use minimax
```

配置 claude-code 使用 Xiaomi Token Plan 套餐

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## Usage

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yolo` | 自動批准所有操作（--dangerously-skip-permissions 的別名） |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude use](/mod/claude/use.md) | 配置 claude-code 使用指定的第三方模型提供商 |
| [x claude unuse](/mod/claude/unuse.md) | 移除 claude-code 的第三方模型提供商配置，恢復使用默認 Anthropic API |
| [x claude openrouter](/mod/claude/openrouter.md) | 啓動 claude-code 並通過 OpenRouter 接入 AI 模型 |
| [x claude deepseek](/mod/claude/deepseek.md) | 啓動 claude-code 並接入 DeepSeek 模型 |
| [x claude kimi](/mod/claude/kimi.md) | 啓動 claude-code 並接入 kimi code 模型 |
| [x claude moonshot](/mod/claude/moonshot.md) | 啓動 claude-code 並接入 Moonshot AI 模型 |
| [x claude zhipu](/mod/claude/zhipu.md) | 啓動 claude-code 並接入智譜模型 |
| [x claude siliconflow](/mod/claude/siliconflow.md) | 啓動 claude-code 並接入硅基流動 API 模型 |
| [x claude doubao](/mod/claude/doubao.md) | 啓動 claude-code 並接入豆包模型 |
| [x claude ali](/mod/claude/ali.md) | 啓動 claude-code 並接入阿里雲百鍊模型 |
| [x claude baidu](/mod/claude/baidu.md) | 啓動 claude-code 並接入百度千帆模型 |
| [x claude tencent](/mod/claude/tencent.md) | 啓動 claude-code 並接入騰訊雲模型 |
| [x claude mthreads](/mod/claude/mthreads.md) | 啓動 claude-code 並接入摩爾線程模型 |
| [x claude minimax](/mod/claude/minimax.md) | 啓動 claude-code 並接入 MiniMax 模型 |
| [x claude skill](/mod/claude/skill.md) | 管理 Claude Skills |
| [x claude statusline](/mod/claude/statusline.md) | 管理 Claude Code 的狀態欄組件（等同於 x theme statusline） |
| [x claude usage](/mod/claude/usage.md) | 分析 token 的使用情況和成本 |
| [x claude session](/mod/claude/session.md) | 管理 Claude Code 的本地會話數據 |
| [x claude create](/mod/claude/create.md) | 初始化創建 Claude Code 的插件、技能、鈎子等 |
| [x claude setting](/mod/claude/setting.md) | 管理 Claude Code 的本地設置配置文件 |
| [x claude attribution](/mod/claude/attribution.md) | 管理 AI 生成內容的署名配置 |
