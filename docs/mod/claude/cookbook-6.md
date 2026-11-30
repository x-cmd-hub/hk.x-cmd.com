---
url: /mod/claude/cookbook-6.md
---

# Claude Code 接入 OpenRouter 多模型網關教程 - x claude openrouter 配置指南

[OpenRouter](https://openrouter.ai) 是一個統一的 LLM API 網關，把 Anthropic、OpenAI、Google、Meta、DeepSeek 等廠商的數百個模型聚合在同一個 OpenAI 兼容接口下。本教程將帶你用 `x claude openrouter` 完成整個接入流程。

## 🚀 快速上手

整個流程只需三步：獲取 Key → 初始化配置 → 啓動 Claude Code。

::::ol
:::li 獲取 OpenRouter API Key
前往 [openrouter.ai/keys](https://openrouter.ai/keys) 註冊賬號並創建一個新的 API Key。建議為 Claude Code 單獨創建一個 Key，便於後續按用途管理用量與額度。
:::

:::li 配置 OpenRouter
一行命令進入交互式初始化：
```bash
x openrouter init
```
系統會提示你粘貼剛才獲取的 API Key，並可順便設置默認主模型與子代理模型。配置完成後，x-cmd 會把 Key、端點與默認模型安全地寫入環境變量，供 `x claude openrouter` 與其他 OpenRouter 相關模組讀取。

![1](/image/mod/claude.4_1.webp)
:::

:::li 啓動 Claude Code
完成初始化後，在終端運行：
```bash
x claude openrouter
```
x-cmd 會自動把以下環境變量注入到 Claude Code 進程：

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` —— 把請求路由到 OpenRouter 網關
- `ANTHROPIC_AUTH_TOKEN=<你的 OpenRouter Key>` —— 替換官方鑑權
- `ANTHROPIC_MODEL` —— 啓動時使用的默認主模型
- `ANTHROPIC_SMALL_FAST_MODEL` —— 子代理使用的輕量模型

啓動後即可像往常一樣與 Claude Code 對話：文件讀寫、代碼搜索、終端命令、Agent Skills 等能力都不會因為切換後端而受到影響。
:::
::::

## 🧠 在 Claude Code 中切換模型

OpenRouter 網關的價值在於"一個端點，多個模型"。接入完成後，你可以在不重啓 Claude Code 的情況下切換底層模型：

- **啓動前指定**：在 `x openrouter init` 交互式過程中選擇主模型與子代理模型，例如 `anthropic/claude-sonnet-4.5`、`openai/gpt-5.4`、`google/gemini-2.5-pro`、`deepseek/deepseek-chat` 等。
- **運行中切換**：在 Claude Code 對話框中使用 `/model` 命令選擇當前會話使用的模型，切換即時生效。
- **按需對比**：在同一個項目裏針對不同子任務使用不同模型（例如架構設計用 Claude、補全與輕量任務用更便宜的 Flash 模型）。

完整可選模型列表可在 [openrouter.ai/models](https://openrouter.ai/models) 瀏覽，並按價格、上下文長度、是否支持工具調用等維度篩選。

## ❓ 常見問題 (FAQ)

### 💸 Q1：使用 OpenRouter 的成本如何？

OpenRouter 採用透明的按 Token 計費模式，通常比直接調用官方 API 更具性價比。你可以在 OpenRouter 控制台實時查看使用情況和費用。

### 🛠️ Q2：Claude Code 的原有功能會受影響嗎？

不會。`x claude openrouter` 只是更換了推理引擎，Claude Code 的文件操作、代碼搜索、終端執行等核心能力完全保留。

### 🚀 Q3：哪個模型最適合我？

這取決於你的具體需求：
- 追求最新技術棧支持 → **GPT-5**
- 重視代碼質量和架構 → **Claude 4.5 Sonnet**
- 需要多語言支持 → **Gemini Pro**
- 偏好開源生態 → **Llama 3**

建議在實際項目中嘗試不同模型，找到最適合你工作風格的 AI 夥伴。
