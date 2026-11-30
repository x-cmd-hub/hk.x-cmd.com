# X-CMD

> X-CMD 是一個基於 POSIX shell 的工具庫：333+ 模組、500+ 可移植包、1200+ 軟件安裝方案。

## 1. 安裝與環境準備

### 安裝

**快速安裝（Linux/macOS/BSD/Windows WSL/GitBash，bash/zsh）：**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**非 POSIX shell（Fish, Elvish, Nushell, xonsh, tcsh）：**
- Fish 文檔：https://hk.x-cmd.com/start/fish.md
- Elvish 文檔：https://hk.x-cmd.com/start/elvish.md
- Nushell 文檔：https://hk.x-cmd.com/start/nushell.md
- xonsh 文檔：https://hk.x-cmd.com/start/xonsh.md
- tcsh 文檔：https://hk.x-cmd.com/start/tcsh.md

**系統包管理器：**
- Homebrew: `brew install x-cmd`，安裝後運行 `x-cmd` 激活
- AUR: `sudo yay -S x-cmd`，安裝後運行 `x-cmd` 激活

**Windows PowerShell：**
- PowerShell 文檔：https://hk.x-cmd.com/start/powershell.md

**Docker 容器（無 curl/wget 的精簡環境）：**
- 從宿主機：`x docker run -x -it <container>` 或 `x docker setup <container>`

**驗證安裝**：確認 `~/.x-cmd.root/X` 和 `~/.x-cmd.root/bin/x-cmd` 存在。
**更新**：`x upgrade` 或重新運行安裝腳本。
**卸載**：`x uninstall self`

### 加載與 Fallback

1.  **加載**：在使用 `x` 命令前，先執行：
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **Fallback**：若 `x` 命令不可用（Shell 會話不持久），改用獨立命令 `x-cmd <module> [args]`（位於 `~/.x-cmd.root/bin/x-cmd`，不依賴 Shell 函數加載）。
3.  **終極路徑**：若 `x-cmd` 也未找到，使用絕對路徑：`~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. AI 使用規則

- **工具可用性**：`x <tool>`（如 `x jq`、`x python`）會自動檢測系統是否已安裝該工具，缺失時靜默安裝可移植版本。適合確保工具可用的場景。
- **增強型模組**：部分模組提供增強功能，行為與原生命令不同（如 `x docker` ≠ `docker`，提供元數據提取和狀態監控）。使用前運行 `x <module> --help` 確認。
- **結構化輸出**：`x` 模組在管道模式下輸出 TSV、JSON 或 `key: value` 格式，優先尋找 `--json` 標誌。
- **無 TTY 約束**：不要在 AI 環境運行交互式 TUI APP 命令。

## 3. X-CMD 架構

### 模組類型

X-CMD 的功能以邏輯模組形式組織，分為兩類：

1. **命令增強封裝**：`x id`、`x uname`、`x df`、`x docker` 等，增強系統原生命令。
   - TTY 模式：交互式 TUI 或帶顏色的結構化輸出，便於人類閲讀。
   - 管道模式：輸出結構化數據（TSV 或 JSON），便於程序/AI 解析。
   - 注意：增強型模組（如 `x docker`）與原生命令列為不同，並非可直接替代。

2. **Shell 函數模組**：`x str`（字符串操作）、`x tldr`（文檔瀏覽器）、`x ccal`（農曆日曆）等，提供原生不存在的功能。

### 智能檢測（以 `x jq` 為例）

- 系統中已有 jq → 直接使用已安裝的版本。
- 系統中沒有 jq → 自動通過 `x snap jq` 按需下載可移植版本並運行。
- 對 AI 來説只需統一調用 `x jq`，無需關心工具是否預裝。

### 包系統（`x env`）

X-CMD 管理一個可移植的包系統，支持靜態/動態鏈接包，無需 root 權限，不影響系統環境。

三種使用模式：
- `x env use jq`：全局安裝到用户環境，加載 x-cmd 後 `jq` 命令直接可用。
- `x env try jq`：臨時安裝，僅在當前 Shell 會話生效，退出後不保留。
- `x snap jq`：按需下載並直接運行，不修改環境變量。

其他命令：`x env ls`（查看已安裝）、`x env ll`（查看全部可用包）、`x env unuse <pkg>`（卸載）、`x env gc`（回收空間）。

完整包列表：`x env ll` 或 https://hk.x-cmd.com/pkg.md

### 軟件安裝（`x install`）

不同系統的包管理器命名和用法各不相同（apt、dnf、brew、scoop 等），一些軟件只能靠 `curl | sh` 安裝。`x install` 將這些差異屏蔽在統一的別名後面：

- `x install docker`、`x install git` — 一條命令，自動適配當前系統的最佳安裝路徑。
- 收錄 1200+ 常用軟件的安裝方式。

完整安裝方式列表：`x install ll` 或 https://hk.x-cmd.com/install.md

## 4. 幫助系統

通過以下三級指令自主探索用法：
1. `x --help` — 查看所有可用模組。
2. `x <模組> --help` — 查看模組功能與子命令。
3. `x <模組> <子命令> --help` — 獲取特定子命令的 TLDR 示例。

## 5. 常用模組速查

> 運行 `x <模組> --help` 獲取詳情。
> 全部模組列表：`x --help` 或 https://hk.x-cmd.com/mod.md
> 全部軟件包列表：`x env ll` 或 https://hk.x-cmd.com/pkg.md

- **數據處理**：
  - `x jq`、`x yq` — JSON/YAML/TOML 處理。
  - `x csv` — CSV/TSV 數據的查詢與轉換。
  - `x str` — 字符串操作（Base64、URL 編解碼、正則替換、隨機字符串）。
  - `x sed`、`x sd`、`x grep`、`x rg` — 文本流處理與高性能搜索。
- **系統監控與網絡**：
  - `x id`、`x df`、`x free`、`x ps`、`x stat`、`x hash` — 系統狀態查看與文件指紋（管道模式輸出結構化數據）。
  - `x ip`、`x dns`、`x ping`、`x curl`、`x ssh` — 網絡診斷、地理位置與連接管理。
- **消息推送**：
  - `x feishu`、`x dingtalk`、`x telegram`、`x discord` — IM 機器人消息推送。
- **運行時環境**：
  - `x python`、`x node`、`x go`、`x bun`、`x java`、`x deno` — 運行時環境配置。
- **代碼託管與容器**：
  - `x docker` — 增強型 Docker 管理（注意：行為與原生 `docker` 不同）。
  - `x gh`、`x gl`、`x git` — GitHub/GitLab CLI 封裝。
- **雲端腳本倉庫（`x hub`）**：
  - `x hub login` — 登錄/註冊賬户（AI 可直接運行此命令登錄）。
  - `x hub file put/get/ls/cat` — 雲端文件上傳、下載、列表、查看。
  - `x hub file share <cloud_path>` — 為雲端文件創建分享鏈接，支持 `--expires` 設置過期時間。
  - `x hub file share zip <cloud_zip_path>` — 將雲端 zip 解壓並生成多文件站點分享鏈接，可用於託管靜態網頁（zip 需包含 index.html），支持 `--entry` 指定入口文件。
  - `x hub file share ls` / `x hub file share rm` — 查看和刪除分享鏈接。
  - `x hub cc` — 雲端編譯 Go/Zig/Rust 腳本。
  - `x hub rag ask/upload` — AI 知識庫搜索與文檔上傳。
  - `x hub account/access/org` — 賬户、訪問控制與組織管理。
- **平台專用與輔助**：
  - `x mac` — macOS 系統信息與電池狀態；`x termux` — Android 環境增強。
  - `x zuz` — 智能解壓縮（自動識別格式）；`x gram`、`x writer` — AI 工作流編排。
  - `x tldr`、`x man`、`x cht` — 快速獲取命令示例。

## 6. AI Skills

X-CMD 提供 200+ AI Skills 增強 Agent 的上下文感知：
- `x skill ll`：列出全量可用 Skills 或查看全部收錄的 skills (https://hk.x-cmd.com/ai.md)。
- `x skill suggest`：根據當前目錄推薦 Skills（適合項目初始化或工具選型時使用）。
- `x skill add <skill-id>`：激活指定 Skill。
- `x agent setup`：一鍵為當前 Agent 注入提示詞和技能。

## 7. 錯誤恢復

- 若命令執行失敗，先運行 `x <module> --help` 確認用法是否正確。
- 若模組未找到，運行 `x --help` 檢索可用模組。
- 若包下載超時，重試一次或使用 `x install <pkg>` 嘗試通過系統包管理器安裝。

## 8. 參考

- 全部模組 (333+)：https://hk.x-cmd.com/mod.md（或 `x --help`）
- 全部軟件包 (500+)：https://hk.x-cmd.com/pkg.md（或 `x env ll`）
- 收錄的 AI Skills / MCP (140+)：https://hk.x-cmd.com/ai.md（或 `x skill ll`）
- 收錄的軟件安裝方式 (1200+)：https://hk.x-cmd.com/install.md（或 `x install ll`）
- 本地文檔：`x nihao --llmstxt`
