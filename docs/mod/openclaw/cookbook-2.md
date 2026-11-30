---
url: /mod/openclaw/cookbook-2.md
---

# 配置 1，先從連接大模型開始，並用管理頁面先用為快

::: danger ⚠️ 安全提示
OpenClaw 是一個強大的 AI Agent（智能體）平台，具備執行復雜任務的能力。<br>為防止智能體失控或持續運行，X-CMD 提供了"最後手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

該工具可作為"緊急制動"手段，可執行以下操作：
- 強制熔斷：立即終止所有相關的智能體進程；
- 數據保全：歸檔智能體的記憶數據；
- 徹底清理：清除原始運行目錄，根除其自動恢復運行的風險。

相關閲讀：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 發佈 0.7.15，一句命令殺死所有運行的 Agent](https://x-cmd.com/blog/260201)
:::


配置並不難，只是需要一些耐心 ～ 為了讓整個過程更系統，更容易理解，我們把配置分成 2 個主要板塊：

1. 為了連通 AI 大腦，需要配置訪問大語言模型的認證
2. 為了能夠從社交軟件接通信息，需要配置社交軟件的登陸認證

我們的教程先幫助你完成 1，因為完成 1 後，就可以在終端或者網頁端快速發信息測試，完成第一個里程碑，然後再打通社交軟件。

注意，其實相對更復雜的第二步並非必須 -- 如果你擁有服務器，並直接使用管理頁面發信息。
<!--

## 配置 openai, claude, gemini API KEY

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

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

### 3. 跳過社交軟件配置（可選）

嚮導會詢問是否配置社交軟件。為了快速跑通流程，這一步我們可以先**跳過**，優先打通網頁端。

![社交軟件配置](/image/mod/openclaw.6_5.webp)

### 4. 配置 Skills 與 Hooks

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

現在，你的第一個里程碑已經達成！ 打開瀏覽器訪問：http://127.0.0.1:18789/chat, 你就可以在網頁裏開始與你的 AI 助手工作了。

## 用 SSL 保護你的服務器

如果你是在獨立服務器，並擁有域名，可以用 certbot 簽名 SSL 來保護你的服務器。

```bash
# 安裝 certbot
x env use certbot
certbot
```
