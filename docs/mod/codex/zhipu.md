---
url: /mod/codex/zhipu.md
---
# x codex zhipu

啓動 codex 並接入智譜模型


::: tip
默認會使用 `x zhipu` 模組配置模型和 API Key，你可以通過運行 `x zhipu init` 命令切換模型或重新配置 API Key
:::

::: tip
從 Codex v0.80.0+ 版本起將廢棄 chat/completions API，僅支持 responses API。如需繼續使用不支持 responses API 的模型，可運行 `x env use codex=v0.80.0` 降級
:::


## Examples

交互配置智譜的 API key，該配置會被用於 codex 模組，同時也會被應用於 zhipu、claude 等 LLM 應用模組

```sh
x zhipu --cfg
```

一句命令直接配置智譜的 API key，該配置會被用於 codex 模組，同時也會被應用於 zhipu、claude 等 LLM 應用模組

```sh
x zhipu --cfg apikey="<your api key>"
```

啓動 codex 並接入智譜模型

```sh
x codex zhipu
```

## Usage

```sh
x codex zhipu|glm
```