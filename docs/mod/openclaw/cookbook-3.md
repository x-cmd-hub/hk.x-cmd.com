---
url: /mod/openclaw/cookbook-3.md
---

# 配置2：讓你的 OpenClaw 打通社交軟件 🦞

::: danger ⚠️ 安全提示
OpenClaw（以前叫 Clawdbot）以及相關的 agent 功能可能存在一定風險。<br>為防止 agent 失控或持續運行，X-CMD 提供了"最後手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

該工具可作為"緊急制動"手段，可執行以下操作：
- 強制終止：立即終止所有相關的 agent 進程；
- 數據保全：歸檔 agent 的記憶數據；
- 徹底清理：清除原始運行目錄，根除其自動恢復運行的風險。

相關閲讀：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 發佈 0.7.15，一句命令殺死所有運行的 Agent](https://x-cmd.com/blog/260201)
:::

恭喜你，已經進入到最後一項配置。這項配置可能稍微需要一些耐性。

OpenClaw 的核心是一個 **Gateway（網關）**。無論你連接的是哪個軟件，所有的信息最終都會匯聚到這個網關處理。

從上手容易角度，我們推薦你首選 WhatsApp 和 Telegram；如果你在中國大陸訪問，那麼推薦飛書（Lark）和企業微信。

## 1. 社交平台選擇指南

從上手難度和功能豐富度來看，我們對熱門渠道進行了橫向對比：

| 社交軟件 | 配置難度 | 獨立服務器 | 備註 |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (掃碼即用) | 不需要 | 這是最簡單的配置方式 -- 注意在中國大陸不可使用 |
| **Telegram** | ⭐⭐ (需要配置 bot) | 不需要 | 配置好這個 bot 後，後面還能與 x-cmd 和其它 agent 衍生很多玩法，強烈建議 -- 注意在中國大陸不可使用 |
| **Discord** | ⭐⭐⭐ (開發者模式) | 不需要 | 需要創建一個 Discord 應用程序，獲取 Bot 令牌，並進行相應的配置 |
| **飛書 (Lark)** | ⭐⭐⭐ | 不需要 | 需要安裝插件和後台配置。這是在中國大陸最好的配置方式，強烈建議 |
| **企業微信** | ⭐⭐⭐⭐ | **需要** | 需要後台配置，相對更復雜 |
| **iMessage** | ⭐⭐⭐ | 不需要 | 注意，你需要兩個 iMessage 賬號才能完成配置 |

![創建機器人應用](/image/mod/openclaw.5_2.webp)

我們針對使用比較多的 APP 做了以下教程：

- [接入 WhatsApp](/mod/openclaw/cookbook-4.md)
- [接入 Telegram](/mod/openclaw/cookbook-5.md)
- [接入飛書 (Lark)](/mod/openclaw/cookbook-6.md)

我們教程還在不斷補充當中。你可以選擇適合的方式。後續更新更多軟件的接入方式。

## 2. 核心概念：你必須知道的"潛規則"

在開始配置前，請理解以下 OpenClaw 的設計邏輯：

### 🔒 安全配對 (Pairing)

為了防止你的機器人被陌生人騷擾，OpenClaw 默認開啓了**配對模式**。

* **初次接觸**：當你在新渠道（如 Telegram）第一次給機器人發信息時，它會返回一個配對碼。
* **確認授權**：你需要在 OpenClaw 宿主機運行 `openclaw pairing approve <channel> <code>` 才能建立連接。

![安全配對](/image/mod/openclaw.5_4.webp)

### 🤖 獨立對話 vs. 羣聊隔離

* **私聊 (DMs)**：默認共享 Agent 的 `main` 會話。
* **羣聊 (Groups)**：每個羣組都有獨立的會話 ID，防止上下文混淆。
* **提及響應**：在羣聊中，OpenClaw 通常需要被 **@提及 (Mention)** 才會回覆，避免刷屏。

## FAQ

### Q1: 是否只能選擇一種社交軟件

不是，你可配置多個社交軟件。openclaw 把每種不同的社交軟件連接稱之為 channel。

### Q2: 為什麼我的機器人不理我？

請按以下順序排查：

1. **運行 `openclaw doctor`**：這是最好的自檢工具，能發現大部分配置錯誤。
2. **檢查 Intent**：如果是 Discord，檢查 Message Content Intent 是否開啓。
3. **檢查配對**：查看終端是否正在等待你輸入 `pairing approve`。

### Q3: 可以不配置社交軟件就能使用嗎 ？

可以，直接通過 openclaw 的後台發信息給機器人。但你需要配置好密碼，如果在公網和不安全網絡內，並最好配置 SSL。詳情請查看配置1。
