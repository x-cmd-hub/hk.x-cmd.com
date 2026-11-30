---
url: /mod/claude/cookbook-7.md
---

# Claude Code 狀態欄主題定製工具 - x claude stl 70+ 配色方案

使用 `x claude stl` 命令控制 Claude Code 終端界面最底部的狀態欄（Status Line），打造屬於你個人的 Claude Code 沉浸式開發環境。

- 📊 信息概覽：狀態欄不僅是裝飾，更是儀表盤。它能實時展示當前模型、Token 消耗、工作路徑及上下文狀態，讓你在編程時對環境信息一目瞭然。
- 🎨 風格定義：擺脱默認界面。通過切換 el、ice、dracula 等多種配色主題，讓 Claude Code 融入你的終端配色方案。
- 🚀 快速切換：無需繁瑣的配置文件，僅需一行命令即可在不同佈局與風格間自由切換，滿足不同場景下的審美需求。

## 默認主題（el）

如果你希望使用默認的 el (Elegant) 主題風格，可以直接運行 setup 命令。這通常是推薦的初始配置方式。

```bash
x claude stl setup
```

![1](/image/mod/claude.5_1.webp)

## 更多的主題

`x claude stl` 支持多種流行配色方案。使用 `--theme` 參數即可指定你喜歡的主題。

### Ice 主題

適合喜歡清爽、冷色調界面的用户。

```bash
x claude stl setup --theme ice
```

![2](/image/mod/claude.5_2.webp)

### Dracula 主題

經典的深色高對比度主題，適合長時間編程使用。

```bash
x claude stl setup --theme dracula
```

![3](/image/mod/claude.5_3.webp)

## 常見問題 (FAQ)

### Q1: 支持哪些主題？

`x claude stl` 目前內置了 70+ 種精心挑選的配色方案，涵蓋了從經典的 Solarized、Monokai 到現代的 Dracula、Nord 等各種風格，足以滿足絕大多數開發者的審美需求。

你無需記憶所有主題名稱。輸入 `x claude stl setup --theme` 後按下 TAB 鍵，即可查看並選擇當前支持的所有主題列表。

### Q2: 修改主題後需要重啓 Claude Code 嗎？

不需要。x-cmd 旨在提供無縫的配置體驗。通常情況下，運行命令併成功切換主題後，配置會立即生效。你無需中斷當前的工作流或重啓 Claude Code，新的狀態欄風格會即時呈現在你的終端底部。

### Q3: 我可以完全自定義配色或佈局嗎？

當前版本暫未開放用户自定義功能。

目前的機制是基於預設的高質量主題庫進行快速切換。如果你現有的主題庫無法滿足你的需求，或者你有特定的配色方案希望被收錄，歡迎在[項目倉庫提交 Issue 反饋](https://github.com/x-cmd/x-cmd)，我們會考慮在未來的更新中添加支持。
