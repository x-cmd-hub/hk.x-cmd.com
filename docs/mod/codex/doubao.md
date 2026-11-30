---
url: /mod/codex/doubao.md
---
# x codex doubao

啓動 codex 並接入豆包模型


::: tip
默認會使用 `x doubao` 模組配置模型和 Coding Plan API Key，你可以通過運行 `x doubao init` 命令切換模型或重新配置 API Key
:::

::: tip
也可以使用 `export DOUBAO_API_KEY="<your api key>"` 來配置豆包 Coding Plan 的 API key，以便 codex 能正常訪問豆包模型
:::


## Examples

交互配置 doubao 的 Coding Plan API key，該配置會被用於 codex 模組，同時也會被應用於 doubao、claude 等 LLM 應用模組

```sh
x doubao init
```

一句命令直接配置 doubao 的 Coding Plan API key，該配置會被用於 codex 模組，同時也會被應用於 doubao、claude 等 LLM 應用模組

```sh
x doubao --cfg codingapikey="<your api key>"
```

啓動 codex 並接入豆包模型

```sh
x codex doubao
```

## Usage

```sh
x codex doubao
```