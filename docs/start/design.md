---
url: /start/design.md
---

# X-CMD 設計概述

X-CMD 是基於 **POSIX Shell** 與 **AWK** 開發的模組化命令列工具集，針對雲時代的需求進行優化。
它內置了一個無需 Root 權限的 [包管理器](/pkg/.md)，可按需下載和集成開源二進制工具，擴展功能並提升性能。

X-CMD 的設計目標是：**增強命令列的能力，而非完全替代現有工具**，並通過靈活的模組化實現可擴展性。


## 核心功能增強


::::ul
:::li 增強傳統命令
封裝擴展常用 POSIX 命令：
- [`x uname`](/mod/uname.md) - 美化輸出，提升可讀性
- [`x cd`](/mod/cd.md) - [cd 模組](/mod/cd.md)，增強目錄切換，支持快速跳轉
:::
:::li 按需下載工具
內置包管理器整合常用場景：
- [`x jq`](/mod/jq.md) - 結合 [fzf](/pkg/fzf.md) 提供交互式 JSON 處理
:::
:::li 雲服務與 AI 接入
利用 `curl` 封裝實現雲服務訪問：
- [`x gh`](/mod/gh.md) - [gh 模組](/mod/gh.md)，GitHub 管理，友好 UI
- [`x gl`](/mod/gl.md)、[`x gt`](/mod/gt.md)、[`x cb`](/mod/cb.md) - [gl 模組](/mod/gl.md)、[gt 模組](/mod/gt.md)、[cb 模組](/mod/cb.md)，GitLab、Gitee、Codeberg
- [`x tldr`](/mod/tldr.md) - [tldr 模組](/mod/tldr.md)，快速查詢命令示例
- [`x openai`](/mod/openai.md)、[`x gemini`](/mod/gemini.md) - [openai 模組](/mod/openai.md)、[gemini 模組](/mod/gemini.md)，LLM 接入
:::
::::


## 案例分析：tping 模組

[tping 模組](/mod/tping.md) 是 X-CMD 設計理念的典型示例。

### 模組結構
`tping` 分為三個部分：
1. **數據採集（run）**：使用 `curl` 獲取 Telnet 連接數據，處理錯誤，並支持替代下載。
2. **數據解析（parse）**：用 AWK 處理數據，統一格式，兼容不同平台。
3. **數據可視化（vis）**：支持 CSV、TSV、JSON、熱圖、條狀圖等格式，方便用户分析。

詳細實現見：[tping 源碼](https://github.com/x-cmd/x-cmd/tree/main/mod/tping)。

### POSIX SHELL 效率不行 ? 為何用 shell/awk 方案 ? 為什麼不用 Rust/Go 開發 ?

許多人會質疑 shell/awk 的效率，但對於 `tping` 這樣的工具而言，性能瓶頸主要在於網絡連接的建立速度，而非數據處理。awk 處理的數據量通常很小，其性能開銷在現代計算機上可以忽略不計。

而相比編譯型語言, shell/awk 有其它的優勢:

- 二進制文件受限於指令集架構和系統依賴庫，需要針對不同的系統/指令集/依賴庫進行分發，而 shell/awk 代碼幾乎可以在所有系統上運行。
- 在部署的目標平台上, 相較可執行的二進制文件, 文本代碼更為透明, 便於讓用户瞭解, 因此更容易發現篡改, 也方便修改參數, 甚至可以即時修改代碼以調整行為。

#### 為什麼不用 JS/TS/Python 等腳本語言開發

- **預裝率低：**  shell/awk 通常是操作系統自帶的，而 JavaScript/TypeScript/Python 需要額外安裝。
- **啓動時間長：**  這三者的運行時環境啓動時間比 shell/awk 長，在一些需要快速響應的場景中可能成為瓶頸。
- **兼容性問題：** Python 和 JavaScript 的運行時在 musl 系 Linux 上兼容性較差。
- **文本處理效率：** awk 在文本處理方面效率很高。


## 多語言策略

X-CMD 核心為 Shell/AWK，但並非侷限於此。
針對不同場景，X-CMD 會選擇最合適的語言實現：
- 二進制工具：通過 [pkg](/pkg/.md) 下載運行。
- 複雜場景：如 HTML 清理使用 Deno（TypeScript），以保證正確性和效率。
- 模組開發：結合 Shell/AWK 和其他語言，平衡性能與可維護性。

### 示例
`x html clean` 使用 Deno，因為：
- 正則處理存在侷限性。
- HTML 數據量大，需要高效處理。
- Deno 提供更好的運行時安全性。


## X-CMD 作為 Shell 工具庫：為現代 SHELL 腳本提供缺失的功能

X-CMD 也是一個現代 Shell 工具庫，提供：
- JSON/YAML 解析能力。
- 終端 UI 組件。
- 一致的命令調用接口。

> 注意：v1 之前不保證接口完全穩定，推薦關注模組使用而非直接依賴庫接口。


## 設計原則

X-CMD 模組設計遵循三大原則：

::::ul
:::li UI 化
增強命令交互體驗，如 [`ps`](/mod/ps.md)、[`docker`](/mod/docker.md)
:::
:::li AI 化
集成 LLM，提供智能化交互，詳見 [AI-LLM](/start/ai-llm.md)
:::
:::li 持續探索
不斷優化命令和模組
:::
::::


## 核心組件

### 輕量包管理器 [pkg](/pkg/.md)
支持安裝：
- 常用 CLI 工具（jq, busybox, ffmpeg 等）
- 現代 CLI（yq, exa, bat 等）
- 各種運行時（python, node, java 等）
- 各類應用和工具
已收錄約 570 個工具，並持續更新，充分考慮中國地區的網絡環境，所有資源均在中國和國際地區進行託管，確保一致的用户體驗。

### 雲服務和 AI CLI

::::ul
:::li Git 平台 CLI
- [`gh`](/mod/gh.md) - GitHub CLI，比官方 Go 版本更小、功能更強
- [`gt`](/mod/gt.md) - Gitee 支持
- [`gl`](/mod/gl.md)、[`cb`](/mod/cb.md) - GitLab、Codeberg（已完成，待測試發佈）
:::
:::li AI 模組
- [`openai`](/mod/openai.md)、[`gemini`](/mod/gemini.md) - LLM 訪問
- [`txt`](/mod/txt.md)、[`tran`](/mod/tran.md)、[`co`](/mod/co.md) - 命令列流程整合
:::
:::li 公有云 API CLI
開發中，需要大量測試後發佈
:::
::::


### 常用命令增強

- [`x git`](/mod/git.md)、[`x githook`](/mod/githook.md)、[`x gitconfig`](/mod/gitconfig.md)
- [`x cd`](/mod/cd.md) - [cd 模組](/mod/cd.md)，類似 `autojump`、`z`，但使用 shell/awk 編寫

### 其他模組

- [`x theme`](/mod/theme.md) - [theme 模組](/mod/theme.md)，輕量主題管理器，支持 bash/dash/ash/zsh
- [`x hub`](/mod/hub.md) - [hub 模組](/mod/hub.md)，腳本發佈與部署平台（即將發佈）
- [`x ws`](/mod/ws.md) - [ws 模組](/mod/ws.md)，項目環境管理工具，結合 [env](/mod/env.md)/[pkg](/pkg/.md)


## 增強，而非替代：與原生命令的協同

X-CMD 模組並非旨在完全替代原生命令，而是對其進行增強和補充。X-CMD 專注於提升常用功能的使用體驗，並通過靈活的擴展機制，提供更便捷的交互和更強大的功能。

x-cmd 不會試圖完全取代原生命令，原因如下：

- **功能並非完全覆蓋:** 原生命令的每次版本更新都可能引入不兼容性。儘管 x-cmd 更新頻率更高，但它並不會（也不需要）封裝所有原生命令的功能。x-cmd 專注於提升常用功能（約佔 20%）的使用體驗，而非追求功能的完全複製。
- **無法完全替代原生命令的穩定性:** 系統級安裝的原生命令通常優先考慮穩定性。x-cmd 則更側重於提供更便捷的交互和用户體驗增強，但這並不意味着它可以完全替代原生命令在穩定性方面的優勢。

這裏, 我們**以 [docker](/mod/docker.md) 模組為例:**

- `x docker` 可以執行所有 docker 子命令，但模組主要聚焦於鏡像、容器、網絡和日誌等常用功能的管理。
- 對於這些常用場景，x-cmd 提供了更短的別名（例如 `img` 指向 `image`；在交互環境中，`x docker` 可簡寫為 `xd`）以及更豐富的可視化增強。
- 對於腳本場景，在同等條件下，原生 `docker` 命令仍然是首選。

**引入 `x docker` 的價值在於：**

1. **更友好的交互體驗:** x-cmd 提供更短的命令、別名和可視化增強，簡化了常用操作。
2. **緩解原生命令更新的壓力:** 系統級安裝的原生命令通常更新頻率較低，以保證穩定性。x-cmd 可以更高頻地更新，提供非必要的用户體驗增強和腳本優化，而不會影響原生命令的穩定性。
3. **按需下載使用外部命令增強:** x-cmd 可以利用 shell 腳本的優勢，方便地調用外部命令來擴展其功能。這些功能由於二進制大小限制，通常不便於直接集成到原生命令中。x-cmd 則可以按需下載相應的外部命令，實現功能增強。

總而言之，`x docker` 和 `docker` 是兩個不同的工具，雖然在設計 `x docker` 的時候，我們非常重視概念對齊，並避免相同概念但不同實現所帶來的混淆。即便如此，我們希望用户不要將其視為替代品 (drop-in replacement)。

同理，上述原則和思考可延伸到其他模組上，例如 `x git` <sup><code>xg</code></sup> 之於 `git`，`x lua` 之於 `lua`

## [支持我們](/start/support-us.md)

- X-CMD 是一個遵循 Unix 哲學的龐大且有趣的工具集合。
- 我的目標是將其打造成安全、透明、強大的工具集合。
- 它起始於 Bash，卻以 shell/awk 成形，並與一系列現代化腳本生態、開源二進制工具、雲服務、AI/LLM 水乳交融。
- 立足 Unix/Posix 環境，X-CMD 將會成為開源自由開發者的得力助手，集眾智於一身，為想像力和創造力披荊斬棘，開拓無限可能。

現在，我們邀請大家：

- 快速安裝: `eval "$(curl https://get.x-cmd.com)"`
- 更詳細的安裝介紹: [start/install](/start/.md)
- 請多多指教，[多多支持](/start/support-us.md)（向你的朋友推薦，點 star，購買我們的 Hub 服務）

感謝您的支持！
