---
url: /mod/openspec.md
---
# x openspec

為 OpenSpec 設計的增強模組，幫助用户快速安裝並使用 openspec。

OpenSpec 是一個輕量級的規範驅動框架，旨在通過規範化的 spec-driven 開發流程，協調人類與 AI 編碼助手之間的協作。

它支持包括 Claude Code、Codex 和 Cursor 在內的十幾種主流 AI 工具，運行無需任何 API 密鑰，也無需依賴任何 MCP。

## Examples

初始化項目

```sh
x openspec init
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openspec init](/mod/openspec/init.md) | 初始化項目 |
| [x openspec update](/mod/openspec/update.md) | 更新 OpenSpec 指令文件 |
| [x openspec list](/mod/openspec/list.md) | 列出項目（默認為變更）。使用 --specs 列出規範。 |
| [x openspec view](/mod/openspec/view.md) | 顯示規範和變更的交互式儀表板 |
| [x openspec change](/mod/openspec/change.md) | 管理 OpenSpec 變更提案 |
| [x openspec archive](/mod/openspec/archive.md) | 歸檔已完成的變更並更新主規範 |
| [x openspec spec](/mod/openspec/spec.md) | 管理和查看 OpenSpec 規範 |
| [x openspec validate](/mod/openspec/validate.md) | 驗證變更和規範 |
| [x openspec show](/mod/openspec/show.md) | 顯示變更或規範 |
