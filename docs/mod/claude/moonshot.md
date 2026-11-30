---
url: /mod/claude/moonshot.md
---
# x claude moonshot

啓動 claude-code 並接入 Moonshot AI 模型


::: tip
使用 `x moonshot --cfg apikey="<your api key>"` 來配置 API key，以便 claude-code 能正常訪問 Moonshot AI 模型
:::


## Examples

交互配置 Moonshot 的 API key，該配置會被用於 claude 模組，同時也會被應用於 moonshot、codex 等 LLM 應用模組

```sh
x moonshot init
```

一句命令直接配置 Moonshot 的 API key，該配置會被用於 claude 模組，同時也會被應用於 moonshot、codex 等 LLM 應用模組

```sh
x moonshot --cfg apikey="<your api key>"
```

啓動 claude-code 並接入 Moonshot AI 模型

```sh
x claude moonshot
```

## Usage

```sh
x claude moonshot
```