---
url: /mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

持久化配置（寫入文件，跨 shell 會話生效）


::: info 關鍵配置項：
- zero_harness: 默認 AI 工具（內部有時也稱為 harness）



Claude 系列: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

其他: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## Examples

示例: 設置 Claude 為默認 AI 工具

```sh
x agent --cfg zero_harness=claude
```

示例: 查看當前配置

```sh
x agent --cfg cat
```

示例: 重置所有配置

```sh
x agent --cfg clear
```

## Usage

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `zero_harness=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | 清除所有配置，恢復默認 |
| [x agent --cfg cat](#x-agent-cfg-cat) | 查看當前保存的配置值 |


### x agent --cfg clear

清除所有配置，恢復默認


- **Usage**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

查看當前保存的配置值


- **Usage**:

```sh
x agent --cfg cat
```