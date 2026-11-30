---
url: /mod/codex/minimax.md
---
# x codex minimax

啓動 codex 並接入 MiniMax 模型


::: tip
默認會使用 `x minimax` 模組配置模型和 API Key，你可以通過運行 `x minimax init` 命令切換模型或重新配置 API Key
:::

::: tip
通過 MiniMax Token Plan 的 Responses 協議端點接入，需在 MiniMax 開放平台開通 Token Plan 並獲取 API Key
:::


## Examples

交互配置 MiniMax 的 API key，該配置會被用於 codex 模組，同時也會被應用於 minimax、claude 等 LLM 應用模組

```sh
x minimax init
```

一句命令直接配置 MiniMax 的 API key，該配置會被用於 codex 模組，同時也會被應用於 minimax、claude 等 LLM 應用模組

```sh
x minimax --cfg apikey="<your api key>"
```

啓動 codex 並接入 MiniMax 模型

```sh
x codex minimax
```

## Usage

```sh
x codex minimax|mm
```