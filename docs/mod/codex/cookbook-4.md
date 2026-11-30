---
url: /mod/codex/cookbook-4.md
---

# `x codex skill` - 聚合社區智慧，讓你的 AI 助手瞬間掌握萬物解析與自動化能力

**Skill（技能）** 是 AI 助手能力的延伸。如果説大模型是“大腦”，那麼 Skill 就是它的“工具箱”。通過 x codex skill 命令，你可以快速從 x-cmd 社區 獲取現成的技能（如文檔解析、代碼分析、API 調用等），並將其無縫集成到你的工作流中。

## 發現技能：探索社區的智慧

在開始之前，你可以瀏覽 x-cmd 社區預設的技能庫。這些技能針對各種生產力場景進行了深度優化。

```bash
# 查詢社區共享的 Agent Skills 列表
x codex skill ll
```

![1](/image/mod/codex.4_1.webp)

- 識別標識符：列表會展示如 anthropics/docx (Word 解析) 或 anthropics/frontend-design (前端設計) 等標識符。

- 查看詳情：你可以通過該命令快速定位適合當前任務的 Skill。

## 安裝技能：即插即用

當你發現某個技能符合項目需求時，使用 add 命令即可實現“一鍵增強”。

```bash
# 為當前項目添加 docx 深度解析技能
x codex skill add anthropics/docx
```

- 自動化操作：該命令會自動創建 `.codex/skills` 目錄，並將 anthropics/docx 技能的相關文件下載進去。
- 零配置加載：無需修改任何全局配置。當你運行 x codex 時，AI 會自動掃描該目錄並“覺醒”相關能力


## 管理技能：保持項目輕量

隨着項目的演進，你可能需要清理或更新你的工具箱。

### 查看已安裝技能

確認當前項目環境下 AI 擁有哪些“特異功能”：

```bash
x codex skill ls
```

### 移除不再需要的技能

保持項目整潔，避免 AI 在處理簡單任務時因技能過多而產生干擾：

```bash
x codex skill rm anthropics/docx
```

## 常見問題 (FAQ)

### Q: 我可以自定義技能嗎？

當然可以！你只需在 `.codex/skills` 下新建文件夾，編寫執行腳本和 SKILL.md 即可。

### Q: 我可以從 GitHub URL 直接添加技能嗎？

`x codex skill add` 正在不斷迭代，未來將支持直接通過 GitHub URL 或私有 Git 倉庫地址添加技能。
