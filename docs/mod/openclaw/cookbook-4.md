---
url: /mod/openclaw/cookbook-4.md
---

# 🚀 快速上手：在 WhatsApp 上使用 OpenClaw

::: danger ⚠️ 安全提示
OpenClaw 是一個強大的 AI Agent（智能體）平台，具備執行復雜任務的能力。<br>為防止智能體失控或持續運行，X-CMD 提供了"最後手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

該工具可作為"緊急制動"手段，可執行以下操作：
- 強制熔斷：立即終止所有相關的智能體進程；
- 數據保全：歸檔智能體的記憶數據；
- 徹底清理：清除原始運行目錄，根除其自動恢復運行的風險。

相關閲讀：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 發佈 0.7.15，一句命令殺死所有運行的 Agent](https://x-cmd.com/blog/260201)
:::


想在 WhatsApp 上擁有一個隨時待命的 AI 助手嗎？無論是幫你寫代碼、翻譯文檔，還是單純的閒聊，**OpenClaw**（原名 Clawdbot）能通過 WhatsApp Web 協議將大模型能力無縫接入你的手機。

本教程將帶你跳過繁瑣的理論，直接進入實戰。

## 🛠️ 第一步：安裝 OpenClaw

為了更好使用 OpenClaw，我們打造了 openclaw 模組。用户可以一鍵安裝使用:

```bash
x openclaw --install
```

注意，這個命令除了安裝 openclaw 之外，還會安裝運行 openclaw 所需要的常用命令工具，如收發工具，等等。另外，如果你在 macOS，還會調用 brew 安裝 macOS 平台特有的工具。

> 如果你沒有 brew，可以運行 `x i brew` 來快速安裝 brew

---

## 採用官方的嚮導來配置

```bash
x openclaw onboard
```

### 1. 選擇配置模式

啓動後，閲讀並同意條款，你將看到兩個選項：

* **Quickstart（快速啓動）**：推薦選項。自動引導完成核心配置，後續可通過 `x openclaw configure` 修改。
* **Manual（手動配置）**：適合高級用户自定義細項。

這裏我們選擇 **Quickstart**。

### 2. 挑選你的 AI 模型

根據你的 API 賬號情況，選擇對應的供應商（OpenAI, Gemini, Claude, Kimi 等）和具體的模型型號。

![配置模型](/image/mod/openclaw.2_1.webp)

### 3. 連接 WhatsApp (掃碼登錄)

在這一步選擇 WhatsApp 後，終端會顯示一個二維碼。打開手機 WhatsApp -> **設置** -> **已連接的設備** -> **關聯設備**，掃描終端裏的二維碼。
掃描成功後，終端會提示 `WhatsApp logged in`。

![配置模型](/image/mod/openclaw.5_2.webp)

### 4. 配置技能（Skills）與鈎子（Hooks）

在嚮導過程中，系統會詢問是否配置預設的“技能”。

* **技能安裝**：可以直接確認安裝。嚮導通常會詢問你使用哪種包管理器，如果你已安裝 Node.js，選擇 **npm** 即可。
* **挑選功能**：你可以根據描述挑選喜歡的技能，或者直接跳過（後續在對話中也能隨時安裝）。

![配置 Skills](/image/mod/openclaw.2_2.webp)

嚮導最後會詢問是否開啓以下三個重要插件，建議全部開啓：

* **`boot-md`（啓動引導）**：在每次機器人啓動時自動加載一段 Markdown 文本。你可以把自定義規則、偏好設置或項目背景寫在這裏。
* **`command-logger`（命令日誌）**：記錄你在終端執行的關鍵操作。這對於後續排查問題和覆盤非常有用。
* **`session-memory`（會話記憶）**：保存聊天狀態，讓機器人在下次啓動後依然能“記得”之前的上下文。

## 啓動 gateway

配置完成後，執行以下命令啓動服務：

```bash
x openclaw gateway
```

![啓動 gateway](/image/mod/openclaw.2_3.webp)

如果你的系統是 linux，且沒有安裝 systemd，你可以執行以下命令啓動服務：

```bash
x openclaw start
```

啓動後就可以在 WhatsApp 上跟你的 AI 助理聊天了。

![測試連接](/image/mod/openclaw.4_1.webp)

---

## ❓ 常見問題 (FAQ)

| 問題 | 解決方法 |
| --- | --- |
| **二維碼顯示亂碼？** | 嘗試放大終端窗口，或更換支持 UTF-8 的終端（如 iTerm2, VS Code Terminal）。 |
| **經常斷開連接？** | 確保運行 OpenClaw 的設備沒有進入睡眠模式，且網絡穩定。 |
| **機器人不回覆？** | 檢查 `openclaw gateway` 的日誌。如果是羣聊，默認需要 **@機器人** 才會觸發回覆。 |
