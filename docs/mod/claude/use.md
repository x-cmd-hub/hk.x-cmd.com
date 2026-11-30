---
url: /mod/claude/use.md
---
# x claude use

配置 claude-code 使用指定的第三方模型提供商


::: tip 使用 `use` 命令可以將 claude-code 切換到第三方模型提供商（如 DeepSeek、Kimi 等）。
該命令會修改 ~/.claude/settings.json 文件，設置相應的環境變量。

支持的提供商：ds/deepseek、kimi、mm/minimax、mt/mthreads、glm/zhipu、sili、openrouter、doubao、ali、baidu、tencent、custom/other



場景選擇：
- 如果你需要即調即用不同模型，可以使用 `x claude mm`（MiniMax）、`x claude glm`（智譜）、`x claude or`（OpenRouter）等命令，這些命令會從對應模組獲取 API Key 直接運行 claude-code
- 如果你希望 claude 命令永久使用特定廠商模型（例如希望每次運行 `claude` 直接使用智譜 glm），則使用 `x claude use glm`，這會將配置寫入 ~/.claude/settings.json
- 如果你只想在當前項目使用特定廠商，可使用 `x claude use --project glm`，這會將配置寫入當前項目的 .claude/settings.local.json
:::


## Examples

配置 claude-code 使用 DeepSeek V4 模型（全局）

```sh
x claude use ds
```

在當前項目使用智譜 glm 模型（僅影響當前項目）

```sh
x claude use --project glm
```

在當前項目使用 MiniMax 模型（僅影響當前項目）

```sh
x claude use --project mm
```

配置 claude-code 使用 Xiaomi Token Plan 套餐

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

配置 claude-code 使用本地 ollama 服務的 gpt-oss:20b 模型

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## Usage

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 模型提供商名稱<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | 自定義 API 端點 URL |
| `#3` | API 密鑰 |
| `#4` | 模型名稱 |
| `#5` | Fast 模型名稱（可選，默認為模型名稱） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--project`, `-p` | 將配置寫入項目級 settings.local.json（.claude/settings.local.json）而非全局配置 |
