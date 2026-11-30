---
url: /mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

查看網關服務狀態


::: tip 默認輸出為人類友好的分塊文本格式，包含 Overview / Heartbeat / IM Connections / Cron Jobs。
需要機器可讀數據時，使用 `x claw status --yaml`。
:::


## Examples

場景: 快速檢查網關服務是否運行，以及各 IM 連接和 Agent 狀態

```sh
x claw status
```

場景: 輸出 YAML 格式供腳本解析

```sh
x claw status --yaml
```

## Usage

```sh
x claw status [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yaml` | 輸出機器可讀的 YAML 格式（與原 x claw status 行為一致） |
