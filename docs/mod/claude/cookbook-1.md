---
url: /mod/claude/cookbook-1.md
---

# Claude Code 快速上手指南 - x claude 使用教程

本指南將幫助你在幾分鐘內瞭解 x claude 的常用功能，並快速上手使用 Claude Code，體驗智能 AI 編程代理的功能。

## 一、零門檻！自動安裝並啓動 Claude Code

**你無需手動安裝 Claude Code**。當你運行 x claude 命令時，x-cmd 會自動檢測當前環境是否已經安裝 Claude Code。
如果尚未安裝，x-cmd 將自動為你下載安裝並完成配置，全程無需手動操作，無需手動部署 Node.js 或處理依賴安裝。

## 二、模型自由切換！接入 Claude、DeepSeek、Gemini、ChatGPT、Kimi、glm 等 AI 模型

### 接入 Claude 官方模型

Claude Code 默認使用 Anthropic 的 Claude 系列模型（如 Claude Sonnet 4.5、Claude Opus 4.1 等）。使用這些模型需要登錄你的 Claude 賬户。

- 登錄方式：首次運行 x claude 時，系統會自動提示你登錄。你可以選擇以下任一方式：
    * Claude.ai 賬户（推薦）：適合個人訂閲用户。直接使用你的 Claude.ai 賬號登錄即可，無需額外配置。
    * Claude Console 賬户：適合開發者和企業用户。通過 API Key 登錄，按實際使用量計費，能提供更靈活的付費方式和更高的使用配額。

![1](/image/mod/claude.1_1.webp)

登錄完成後，你的憑證將自動加密保存在本地。後續使用時無需重複登錄，系統會自動讀取已保存的憑證信息。

### 接入 DeepSeek/Gemini 等模型

除了 Cluade 系列模型，x claude 還支持接入其他 AI 模型作為 Claude Code 的後端驅動。

例如，你可以輕鬆將 Claude Code 切換為使用 DeepSeek 模型：
```bash
x deepseek init
x claude ds
```

![2](/image/mod/claude.1_2.webp)

執行以上命令後，Claude Code 將自動使用 DeepSeek 模型進行對話與編程輔助。同理，你也可以根據需要接入 Gemini、Kimi、Zhipu 等模型。

更多、更詳細的模型接入方法請參考相應的文檔：
- [接入 GLM 模型](/mod/claude/cookbook-2.md)
- [接入 DeepSeek 模型](/mod/claude/cookbook-5.md)

## 三、終端黑科技！在 Claude Code 對話中調用 x-cmd

Claude Code 內置了終端命令執行功能，你可以在對話中直接調用 `x` 命令執行系統操作或腳本。具體操作如下：

![3](/image/mod/claude.1_3.webp)

1. 在 Claude Code 的對話中使用 `!` 鍵進入 Bash 模式（Bash mode）。
2. 在對話框中繼續輸入你想執行的 `x` 命令（如 `x ip` 命令），按下回車後 Claude Code 會在終端環境中執行該命令，並將輸出結果自動納入對話上下文中，做進一步的分析、格式化或處理。

你也可以讓 Claude Code 主動調用命令列來完成任務，例如在對話中提及 x-cmd：

```bash
> 使用 x-cmd 獲取並分析網絡接口信息
```

Claude Code 會根據指令生成，執行命令，並返回結構化結果。

## 四、擴展 AI 技能！用 x-cmd 管理 Claude Agent Skills

Claude Code 支持 Agent Skills 機制，能讓你的 Claude Code 可以通過擴展 Skill 更好的處理特定複雜任務，比如遵循品牌規範撰寫技術文檔，執行高級數據分析、或依據最佳實踐審閲代碼。你可以通過 `x claude` 模組的 `skill` 命令來統一管理這些 Skill，以下是常見的用法示例：

1. 查詢可用的專業技能（Skills）：你可以使用 `x claude skill ll` 命令，查詢 **x-cmd 平台與社區**共享的 Agent Skills 列表。
2. 為 Claude Code 添加專業技能：確定需要的技能後，使用 `x claude skill use` 命令可從遠程倉庫或本地路徑快速安裝。

![4](/image/mod/claude.1_4.webp)

> 重要提示：完成安裝後，請務必重啓 Claude Code 以確保新的 Agent Skills 被成功加載和激活。

關於 `x claude skill` 的更多內容，請參閲以下文章：
- [x claude skill - AI 代理專業技能管理](/mod/claude.md)
