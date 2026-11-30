---
url: /mod/claude/minimax.md
---
# x claude minimax

啓動 claude-code 並接入 MiniMax 模型


::: tip
使用 `x minimax --cfg apikey="<your api key>"` 來配置 API key，以便 claude-code 能正常訪問 MiniMax 模型
:::


## Examples

交互配置 MiniMax 的 API key，該配置會被用於 claude 模組，同時也會被應用於 codex 等 LLM 應用模組

```sh
x minimax init
```

一句命令直接配置 MiniMax 的 API key，該配置會被用於 claude 模組，同時也會被應用於 codex 等 LLM 應用模組

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

啓動 claude-code 並接入 MiniMax 模型

```sh
x claude mm
```

## Usage

```sh
x claude minimax|mm
```