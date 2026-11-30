---
url: /mod/codex/deepseek.md
---
# x codex deepseek

啓動 codex 並接入 DeepSeek 模型


::: tip
默認會使用 `x deepseek` 模組配置模型和 API Key，你可以通過運行 `x deepseek init` 命令切換模型或重新配置 API Key
:::

::: tip
從 Codex v0.80.0+ 版本起將廢棄 chat/completions API，僅支持 responses API。如需繼續使用不支持 responses API 的模型，可運行 `x env use codex=v0.80.0` 降級
:::


## Examples

交互配置 deepseek 的 API key，該配置會被用於 codex 模組，同時也會被應用於 deepseek、claude 等 LLM 應用模組

```sh
x deepseek init
```

一句命令直接配置 deepseek 的 API key，該配置會被用於 codex 模組，同時也會被應用於 deepseek、claude 等 LLM 應用模組

```sh
x deepseek --cfg apikey="<your api key>"
```

啓動 codex 並接入 DeepSeek 模型

```sh
x codex ds
```

## Usage

```sh
x codex deepseek|ds
```