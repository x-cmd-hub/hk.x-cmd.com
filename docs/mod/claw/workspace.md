---
url: /mod/claw/workspace.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> workspace

手動檢查並更新 workspace 模板


::: tip 當 workspace 的 AGENTS.md 過期且不支持 RUNONCE.md 機制時，可通過此命令觸發 manager 處理更新。
新機制生效後，後續模板更新會自動通過 RUNONCE.md 處理。
:::


## Examples

示例: 檢查所有 workspace 模板是否需要更新

```sh
x claw workspace check
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw workspace check](#x-claw-workspace-check) | 檢查所有 workspace 的 AGENTS.md 是否比模板舊，並通知 manager 處理 |


### x claw workspace check

檢查所有 workspace 的 AGENTS.md 是否比模板舊，並通知 manager 處理


- **Examples**:

示例: 檢查 workspace 模板更新

```sh
x claw workspace check
```

- **Usage**:

```sh
x claw workspace check
```