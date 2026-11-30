---
url: /mod/claude/openrouter.md
---
# x claude openrouter

啓動 claude-code 並通過 OpenRouter 接入 AI 模型


::: tip
使用 `x openrouter --cfg apikey="<your api key>"` 來配置 API key，以便 claude-code 能通過 OpenRouter 正常訪問 AI 模型
:::


## Examples

交互配置 openrouter 的 API key，該配置會被用於 claude 模組，同時也會被應用於 openrouter、codex 等 LLM 應用模組

```sh
x openrouter init
```

一句命令直接配置 openrouter 的 API key，該配置會被用於 claude 模組，同時也會被應用於 openrouter、codex 等 LLM 應用模組

```sh
x openrouter --cfg apikey="<your api key>"
```

啓動 claude-code 並通過 OpenRouter 接入 AI 模型

```sh
x claude or
```

## Usage

```sh
x claude openrouter|or
```