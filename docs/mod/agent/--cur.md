---
url: /mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

臨時配置（僅當前 shell 會話生效，不寫入文件）


::: info `--cur` 僅臨時切換當前終端會話的默認 AI 工具，不影響已保存的默認配置。
它會覆蓋當前會話的 --cfg 配置。

示例: `x agent --cur set zero_harness=codex` 然後 `x agent request "test"` —— 臨時用 codex，不改動默認設置
:::


## Examples

示例: 臨時切換到 kimi-cli（僅當前終端）

```sh
x agent --cur set zero_harness=kimi-cli
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | 設置臨時配置值 |


### x agent --cur set

設置臨時配置值


- **Usage**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | 臨時默認 AI 工具 |


### x agent --cur set zero_harness=

臨時默認 AI 工具


- **Usage**:

```sh
x agent --cur set zero_harness=
```