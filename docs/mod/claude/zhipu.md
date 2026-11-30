---
url: /mod/claude/zhipu.md
---
# x claude zhipu

啓動 claude-code 並接入智譜模型


::: tip
使用 `x zhipu --cfg apikey="<your api key>"` 來配置 API key，以便 claude-code 能正常訪問智譜模型
:::


## Examples

交互配置智譜的 API key，該配置會被用於 claude 模組，同時也會被應用於 zhipu、codex 等 LLM 應用模組

```sh
x zhipu init
```

一句命令直接配置智譜的 API key，該配置會被用於 claude 模組，同時也會被應用於 zhipu、codex 等 LLM 應用模組

```sh
x zhipu --cfg apikey="<your api key>"
```

啓動 claude-code 並接入智譜模型

```sh
x claude zhipu
```

## Usage

```sh
x claude zhipu
```