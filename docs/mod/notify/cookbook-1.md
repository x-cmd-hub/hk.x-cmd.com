---
url: /mod/notify/cookbook-1.md
---

# 不只是發通知，還能讓 AI Agent 主動提醒你

編譯跑了大半天，切到別的窗口就忘了回來看結果；AI Agent 在後台吭哧吭哧幹了幾分鐘，你不知道它幹完了沒有——這些問題，一條 `x notify` 命令就能解決。

`x notify` 是一個跨平台桌面通知工具，macOS、Linux、Windows / WSL 全平台可用。它會自動識別系統，調用對應的原生通知後端（osascript / notify-send / PowerShell），在任何場景下彈出一條系統通知。

但它的真正價值不止於此——**讓 AI Agent 在任務完成時主動通知你**，這才是 `x notify` 的正確打開方式。

## 快速上手

### 發送基本通知

只需傳入通知內容，標題默認為 `X-CMD Notify`：

```bash
x notify "build finished"
```

### 自定義通知標題

用 `--title`（或 `-t`）指定標題，讓你的通知一眼就能辨認來源：

```bash
x notify --title "Build" "build finished"
```

### 使用自定義圖標

Linux 和 Windows 上可以通過 `--icon`（或 `-i`）指定圖標路徑：

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## 讓 AI Agent 使用通知

AI Agent 在執行長任務時，你不可能一直盯着終端。Agent 幹完了就幹完了，沒有反饋迴路——除非你主動去問。`x notify` 填補了這個缺口：讓 Agent 在完成時彈一條系統通知，你切到任何窗口都能看到。

任何具備 Shell 執行能力的 AI Agent（OpenClaw、Claude Code、Cursor、Windsurf 等）都能直接調用 `x notify`，不需要額外配置。

### OpenClaw

在 OpenClaw 的 skill 定義末尾加上通知調用，任務完成後自動提醒：

```text
完成所有步驟後，執行以下命令發送通知：
x notify --title "OpenClaw" "任務 {task_name} 執行完畢"
```

### Claude Code

Claude Code 具備 Shell 工具權限，直接在對話中告訴它：

```text
生成本週的項目週報，完成後用 x notify 通知我
```

Claude Code 會在任務結束時自動執行 `x notify --title "X-CMD Notify" "週報已生成"`。

如果想更自動化，可以在 `CLAUDE.md` 中寫入 hook 規則，讓 Claude Code 在每次長任務完成後默認發送通知。也可以在 `/skill` 定義中內置通知邏輯。


## 常見問題（FAQ）

### Q: macOS 上 --icon 為什麼不生效？

macOS 的 `osascript display notification` 不支持自定義圖標參數，`--icon` 在 macOS 上會被忽略。該參數僅在 Linux（notify-send）和 Windows（PowerShell）上生效。

### Q: Linux 上提示 notify-send 未找到怎麼辦？

`notify-send` 屬於 `libnotify` 包，按發行版安裝即可：

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: 如何讓 AI Agent（OpenClaw / Claude Code）發送通知？

在 Agent 的 prompt 或 skill 定義中直接寫入 `x notify` 命令。Agent 有 Shell 工具權限時，會自動調用通知。典型用法：

```bash
# 串聯方式
x claude -p "long task" && x notify --title "Agent" "done"

# 內嵌方式（寫在 prompt 中）
任務完成後執行 x notify --title "Agent 任務" "任務已完成"
```

### Q: 消息中包含特殊字符（引號、反斜槓）怎麼辦？

不用管。`x notify` 會自動轉義 `msg` 和 `title` 中的引號和反斜槓，適配各平台的通知接口。直接傳入原始內容即可。

### Q: Windows WSL 下能正常使用嗎？

可以。`x notify` 在 WSL 下通過 PowerShell 發送 Windows 原生通知，無需額外配置，開箱即用。
