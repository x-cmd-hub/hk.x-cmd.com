---
url: /mod/claude/cookbook-11.md
---

# Claude Code 切換 Gemini 3.0 模型教程 - x claude router 配置指南

::: warning 重要提醒
**claude-code-router 已無法正常使用**。Claude Code 在 2.x 版本中變更了內部認證邏輯，而 claude-code-router 未做適配。項目代碼最後一次更新停留在 2026-01-06，疑似已停止維護。

詳情見 [claude-code-router GitHub Issue](https://github.com/musistudio/claude-code-router/issues)。
:::

**`x claude router`** 集成了 [claude-code-router](https://github.com/musistudio/claude-code-router)，讓 Claude Code 不再侷限於 Anthropic 的模型，而是可以接入 Gemini 3.0。

## 第一步：獲取 Gemini API Key

想要體驗 Gemini 3.0，首先需要一把鑰匙：

1.  訪問 [Google AI Studio 平台](https://aistudio.google.com/app/api-keys)，使用 Google 賬號登錄。
2.  點擊 **"Get API key"** 創建密鑰。
    *   *Google 對 Gemini 系列提供免費層級（Free Tier），足以覆蓋個人開發者絕大部分的 Coding 需求。*
    *   *目前 Gemini API 中沒有 gemini-3-pro-preview 的免費層級，你需要將 Google 賬號升級為付費賬號才能繼續體驗 Gemini 3.0。*

## 第二步：配置路由策略

拿到 API Key 之後，按以下步驟即可完成配置。

```bash
# 1. 配置 Gemini API key
x gemini init
# 也可以通過 x-cmd 配置 Gemini 的 API Key -> x gemini --cfg apikey="<your_api>"

# 2. 配置 claude code 使用 Gemini 3.0 模型
x claude router setup --gemini gemini-3-pro-preview
```

## 第三步：啓動 Claude Code!

一切準備就緒，現在是見證“藍星最強”實力的時刻了。

```bash
# 啓動！讓 Gemini 3.0 正式接管你的 Claude Code
x claude router code
```

