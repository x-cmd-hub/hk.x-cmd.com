---
url: /mod/claude/mthreads.md
---
# x claude mthreads

啓動 claude-code 並接入摩爾線程模型


::: tip
使用 `x mthreads --cfg apikey="<your api key>"` 來配置 API key，以便 claude-code 能正常訪問摩爾線程模型
:::


## Examples

交互配置摩爾線程的 API key，該配置會被用於 claude 模組，同時也會被應用於 codex 等 LLM 應用模組

```sh
x mthreads init
```

一句命令直接配置摩爾線程的 API key，該配置會被用於 claude 模組，同時也會被應用於 codex 等 LLM 應用模組

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

啓動 claude-code 並接入摩爾線程模型

```sh
x claude mt
```

## Usage

```sh
x claude mthreads|mt
```