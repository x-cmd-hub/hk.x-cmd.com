---
url: /mod/claude/deepseek.md
---
# x claude deepseek

啓動 claude-code 並接入 DeepSeek 模型


::: tip
使用 `x deepseek --cfg apikey="<your api key>"` 來配置 API key，以便 claude-code 能正常訪問 DeepSeek 模型
:::


## Examples

交互配置 deepseek 的 API key，該配置會被用於 claude 模組，同時也會被應用於 deepseek、codex 等 LLM 應用模組

```sh
x deepseek init
```

一句命令直接配置 deepseek 的 API key，該配置會被用於 claude 模組，同時也會被應用於 deepseek、codex 等 LLM 應用模組

```sh
x deepseek --cfg apikey="<your api key>"
```

啓動 claude-code 並接入 DeepSeek 模型

```sh
x claude ds
```

## Usage

```sh
x claude deepseek|ds
```