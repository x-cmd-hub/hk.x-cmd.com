---
url: /mod/codex/cookbook-1.md
---

# `x codex` - 零門檻使用 Codex，一條命令即可接入 DeepSeek/Kimi/Zhipu，讓終端秒變智能編程助理！

本指南將幫助你在幾分鐘內瞭解 x codex 的常用功能，並快速上手使用 OpenAI Codex，體驗智能 AI 編程代理的強大功能。

## 一、零門檻！自動安裝並啓動 OpenAI Codex

::: tip
你無需手動安裝 Codex
:::

**你無需手動安裝 Codex**。當你運行 x codex 命令時，x-cmd 會自動檢測當前環境是否已經安裝 Codex。
如果尚未安裝，x-cmd 將自動為你下載安裝並完成配置，全程無需手動操作，無需手動部署 Node.js 或處理依賴安裝。

## 二、模型自由切換！接入 ChatGPT、DeepSeek、Kimi、Zhipu 等 AI 模型

### 接入 ChatGPT 模型

Codex 默認使用 ChatGPT 系列的模型（如 gpt-5-codex、gpt-5 等）。要使用這些模型，你需要通過登錄 ChatGPT 賬號或配置 API Key。

登錄方式：首次運行 x codex 時，系統會自動提示你登錄。你可以選擇以下任一方式：

::::ul
:::li ChatGPT 賬户登錄
適合 ChatGPT Plus 或 Team 訂閲用户。直接使用你的 ChatGPT 賬號登錄即可，無需額外配置
:::

:::li API Key 接入
適合開發者和企業用户。按實際使用量計費，能提供更高的併發與調用配額
:::
::::

![1](/image/mod/codex.1_1.webp)

登錄完成後，你的憑證將自動加密保存在本地。後續使用時無需重複登錄，系統會自動讀取已保存的憑證信息。

### 接入 DeepSeek/Kimi 等模型

::: warning 重要提醒
從 Codex v0.80.0+ 版本起，Codex 將 Responses API 作為唯一的推理接口，不再支持 chat/completions API。如果你的目標模型不支持 Responses API（如 DeepSeek），請使用以下方案：

1. **版本降級**：使用 `x env use codex=v0.80.0` 降級到舊版本
2. **替代方案**：使用 Claude Code 配合目標模型

相關討論：
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

除了 ChatGPT 系列模型，x codex 還支持接入其他 AI 模型作為 Codex 的後端驅動。

例如，你可以輕鬆將 Codex 切換為使用 DeepSeek 模型：
```bash
x deepseek init
x codex ds
```

![2](/image/mod/codex.1_2.webp)

執行以上命令後，Codex 將自動使用 DeepSeek 模型進行對話與編程輔助。同理，你也可以根據需要接入 Kimi、Zhipu 等模型。

::: info
更多、更詳細的模型接入方法請參考相應的文檔
:::

更多、更詳細的模型接入方法請參考相應的文檔：
- [接入 DeepSeek 模型](/mod/codex/cookbook-2.md)

## 三、擴展 AI 技能！用 x-cmd 管理 Codex Agent Skills

Codex 已正式支持 Agent Skills 機制，能讓你的 Codex 可以通過擴展 Skill 更好的處理特定複雜任務，比如遵循品牌規範撰寫技術文檔、執行高級數據分析、或依據最佳實踐審閲代碼。你可以通過 `x codex` 模組的 `skill` 命令來統一管理這些 Skill，以下是常見的用法示例：

1. 查詢可用的專業技能（Skills）：你可以使用 `x codex skill ll` 命令，查詢 **x-cmd 平台與社區**共享的 Agent Skills 列表。
2. 為 Claude Code 添加專業技能：確定需要的技能後，使用 `x codex skill use` 命令可從遠程倉庫或本地路徑快速安裝。

關於 `x codex skill` 的更多內容，請參閲以下文章：
- [x codex skill - AI 代理專業技能管理](/mod/codex.md)
