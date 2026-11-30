---
url: /mod/kimi/cookbook-1.md
---

# 比 Claude Code 更快的中文代碼生成工具，國產 AI 編程助手 Kimi Code | x kimi

用 Claude Code 或 Cursor，經常不穩定還超時？

今天給你一個國內直連、中文理解更強、終端操作更溜的選擇——**Kimi CLI**。

## Kimi CLI 是什麼？

Kimi CLI 是 Moonshot AI 推出的終端 AI 編程代理。

| 特性 | Claude Code | Cursor | Kimi CLI |
|------|----------------|--------|----------|
| 網絡 | 需要翻牆 | 需要翻牆 | **國內直連** |
| 中文理解 | 一般 | 一般 | **更強** |
| 終端操作 | 有限 | 無 | **完全掌控** |

## 安裝

一行命令：

```sh
x kimi
```

首次運行自動安裝。升級版本：

```sh
x kimi --upgrade
```

## 核心優勢

### 1. 國內直連，不用翻牆

Claude Code 和 Cursor 都可能受網絡環境影響，Kimi CLI 國內直接可用，響應更快、更穩定。

### 2. 中文理解更強

作為國產 AI，Kimi 對中文指令的理解更精準：

```
幫我寫一個批量重命名圖片的腳本，按拍攝日期重命名
```

比 Claude 更好地理解"拍攝日期"這類中文語境需求。

### 3. 真正的終端原生

按 `Ctrl-X` 切換為 Shell 命令模式，AI 幫你執行任何終端命令：

```
幫我創建一個 React 項目並啓動開發服務器
```

Kimi 會依次執行 `npx create-react-app`、`npm install`、`npm start`，一條龍搞定。

### 4. ACP 協議支持

原生支持 Agent Client Protocol，無縫集成到 Zed、JetBrains 等編輯器：

```json
{
  "agent_servers": {
    "Kimi Code CLI": {
      "command": "kimi",
      "args": ["acp"],
      "env": {}
    }
  }
}
```

## 對比體驗

### 場景：修復報錯

**Cursor**：打開編輯器 → 等待索引 → 右鍵 AI Chat → 粘貼報錯 → 30秒+

**Kimi CLI**：`幫我看看這個報錯 TypeError: Cannot read property 'map' of undefined`，3秒出結果。

### 場景：寫腳本

Kimi 對中文指令的理解更精準，複雜需求也能 hold 住。

## 什麼時候用 Kimi CLI

- 網絡不穩定，響應慢
- 中文指令理解需求多
- 純終端操作場景多
- 想要更快的響應速度

## 總結

- 安裝：`x kimi`
- 升級：`x kimi --upgrade`
- 官網：https://github.com/MoonshotAI/kimi-cli

覺得有用，點個贊再走～
