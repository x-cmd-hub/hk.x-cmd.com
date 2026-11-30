---
url: /mod/claude/siliconflow.md
---
# x claude siliconflow

啓動 claude-code 並接入硅基流動 API 模型


::: tip
使用 `x siliconflow --cfg apikey="<your api key>"` 來配置 API key，以便 claude-code 能正常訪問硅基流動 API 模型
:::


## Examples

交互配置 siliconflow 的 API key，該配置會被用於 claude 模組，同時也會被應用於 siliconflow、codex 等 LLM 應用模組

```sh
x siliconflow init
```

一句命令直接配置 siliconflow 的 API key，該配置會被用於 claude 模組，同時也會被應用於 siliconflow、codex 等 LLM 應用模組

```sh
x siliconflow --cfg apikey="<your api key>"
```

啓動 claude-code 並接入硅基流動 API 模型

```sh
x claude sili
```

## Usage

```sh
x claude siliconflow|sili
```