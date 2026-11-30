---
url: /mod/get-started.md
---

# 什麼是 x-cmd 的 mod（模組）

在 **X-CMD** 中，功能被組織為**模組（mod）**。每一個模組都代表一個獨立的功能單元，具備相對清晰的輸入與輸出，用户無需關注其內部實現邏輯，只需通過簡單直觀的調用方式即可使用。例如：

```bash
x path   # 打開 X-CMD 提供的 PATH 管理 TUI 工具
x ip     # 獲取本地與公網 IP 地址
x ascii  # 查看 ASCII 編碼表
```

這種設計使得用户能夠像“積木”一樣靈活組合模組，快速構建適合自身需求的工作流。

---

**無論是人還是 AI Agent，都可以通過 `x <mod>` 統一調用這些模組。這種設計在 AI 時代尤其重要：**

::::ul
:::li 人與 AI 的共同語言
傳統 CLI 工具語法各異，參數習慣差別大，人記起來費勁，AI 生成命令時也容易出錯。<br>
`x <mod>` 提供了一套人和 AI Agent 都能理解、都能使用的統一語法——同一條命令，人可以手敲，AI 也可以生成和執行，協作不需要翻譯。
:::

:::li 按需自動安裝，零手動配置
AI Agent 執行任務時經常需要 jq、python、ffmpeg 等工具。如果沒裝，任務就斷了。<br>
X-CMD 的模組在首次調用時自動下載對應工具，無需 root 權限，AI 不必關心"怎麼裝"，直接用。
:::

:::li 跨平台一致，不怕換環境
同一條 `x <mod>` 命令在 macOS、Linux、容器中行為一致。<br>
對 AI 來説，這意味着生成一次命令就能到處跑，不用為每個平台寫不同的邏輯。
:::

:::li 開箱即用的能力矩陣
一行安裝腳本，即可獲得 100+ 模組覆蓋的能力：雲 API 調用、包管理、Git 操作、數據處理……<br>
AI Agent 拿到一台乾淨的機器，裝上 X-CMD 就擁有了完整的工具鏈，不需要逐個安裝配置。
:::
::::

## 模組分類與功能説明

X-CMD 提供的模組大致可以分為以下幾類：

::::ul
:::li AI Agents 與大模型
在命令列中調用主流大模型、本地推理引擎，或直接運行 AI Agent 完成編碼任務。

- **AI Agent**：[openclaw](/mod/openclaw), [claude](/mod/claude), [codex](/mod/codex)
- **雲端大模型**：[openai](/mod/openai), [gemini](/mod/gemini), [moonshot](/mod/moonshot)
- **本地大模型**：[llmf](/mod/llmf), [ollama](/mod/ollama), [whisper](/mod/whisper)
:::

:::li 基礎函數與封裝
這類模組提供常用的 **shell/awk 基礎函數**，便於腳本編寫與日常開發。

- **字符串處理**：[str](/mod/str) 模組
- **測試斷言**：[assert](/mod/assert) 模組
:::

:::li 系統命令增強
對現有的系統工具進行補充與改造，使其更直觀、更易用。

- **包管理增強**：[apt](/mod/apt), [apk](/mod/apk), [dnf](/mod/dnf), [pacman](/mod/pacman), [brew](/mod/brew)
- **系統工具增強**：如 [ps](/mod/ps), [id](/mod/id)
- **壓縮與解壓縮**：[z/uz](/mod/zuz)
:::

:::li 命令列工具下載與增強
X-CMD 提供一套統一的機制來獲取並擴展已有工具：

- **基於 pkg 的增強**：如 [jq](/mod/jq), [python](/mod/python), [ffmpeg](/mod/ffmpeg)
- **基於官方腳本的增強**：如 [asdf](/mod/asdf), [brew](/mod/brew)
:::

:::li 輕量級雲服務 Client
通過 shell/awk/curl 實現的輕量化客户端，用於快速調用雲服務或 API。

- **代碼託管**：[GitHub](/mod/gh), [Gitee](/mod/gt), [GitLab](/mod/gl)
- **雲服務**：[gddy](/mod/gddy) for GoDaddy, [bwh](/mod/bwh) for Bandwagon
- **SaaS/數據服務**：[shodan](/mod/shodan), [hn](/mod/hn), [cht](/mod/cht), [tldr](/mod/tldr)
:::

:::li 面向開發、測試與運維的模組
這些模組面向專業用户，覆蓋從環境管理到終端美化等多個層面：

- **開發類**：[git](/mod/git), [gitconfig](/mod/gitconfig), [githook](/mod/githook)
- **環境管理**：無特權安裝包管理工具 [pkg](/pkg/), [env](/mod/env)
- **運維與美化**：面向多服務器環境的終端主題模組 [theme](/mod/theme)
- **輔助工具**：[ascii](/mod/ascii)
:::
::::
