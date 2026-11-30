---
url: /mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

啓動交互式 AI 對話，支持會話複用和 workspace 綁定


::: tip chat 是交互式對話模式，啓動後會進入 AI 工具的原生交互界面
適合需要多輪溝通、逐步澄清、實時探索的場景
:::

::: tip
--workspace 綁定工作目錄，AI 會在該目錄下啓動並讀取 AGENTS.md

--reference-workspace 引用外部工作空間作為只讀上下文
:::


## Examples

示例: 啓動交互式 AI 對話

```sh
x agent chat
```

示例: 在 workspace 中啓動交互式對話

```sh
x agent chat --workspace ./myproject
```

示例: 禁用思考模式，節省 token

```sh
x agent chat --no-thinking
```

## Usage

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 可選的初始提示詞內容，進入交互界面前發送 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--harness` |  | 指定 AI 工具（覆蓋默認配置） |
| `-f`, `--file` |  | 附加文件到初始提示詞（可多次使用） |
| `--workspace` |  | 綁定工作目錄，AI 在該目錄下啓動並讀取上下文 |
| `--reference-workspace` |  | 引用外部工作空間作為只讀上下文 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pipe` | 從管道/標準輸入讀取內容附加到初始提示詞 |
| `--no-thinking` | 跳過 AI 思考過程，直接輸出結果（節省 token） |
