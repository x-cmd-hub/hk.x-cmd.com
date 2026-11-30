---
url: /start/cli-aficionados.md
---

# 關於 x-cmd

`x-cmd`（讀作"x command"）是採用 `POSIX shell` 編寫的**命令列工具集和庫**，旨在幫助用户在命令列以更高效、舒適的方式完成任務。

`x-cmd` 內部以 [mod (模組)](/mod/.md) 方式組織代碼，對外通過 `x <mod>` 命令調用不同功能模組，如 [`x ip`](/mod/ip.md) 命令調用獲取 `ip` 信息相關功能。

## 主要模組

::::ul
:::li 優化傳統命令工具
對傳統命令工具進行包裝，使其更易用並提供更易讀的輸出，如 [`x ping`](/mod/ping.md)、[`x cd`](/mod/cd.md)、[`x apt`](/mod/apt.md)、[`x git`](/mod/git.md)
:::

:::li 包管理器
無需 `root` 權限即可使用的[包管理器](/pkg/get-started.md)，採用 `POSIX shell` 和 `awk` 實現，以輕量且安全的方式獲取並使用第三方開源軟件工具（如 [`node`](/pkg/node.md)、[`fzf`](/pkg/fzf.md)、[`nvim`](/pkg/nvim.md)）
:::

:::li 輕量腳本 CLI
集成命令列常用功能，以更輕量、高效的方式提供，如 [`x theme`](/mod/theme.md)、[`x tldr`](/mod/tldr.md)、[`x ws`](/mod/ws.md)、[`x openai`](/mod/openai.md)
:::
::::

## 作為命令列工具集

在命令列交互場景中，`x-cmd` 是"命令列宇宙"的"無限手套"，模組就像是一顆顆"無限寶石"：

::::ul
:::li x theme
美化命令列，提供 130 多種命令列提示符主題、`symbol` 特性、`emoji` 特性和 `transient` 功能

![x theme](/image/start/other-theme.webp)
:::

:::li x advise
補全殘缺命令，使用 `Tab` 鍵獲取命令補全項和相應建議

![x advise](/image/start/other-advise.cn.webp)
:::

:::li x install / x pkg
下載安裝第三方軟件工具，提供 1000 個軟件工具的安裝方法

![x install](/image/start/other-install.cn.webp)
:::

:::li AI 模組
`x openai` 等模組擁有對 `openai` 等 `LLM` 的訪問能力，如在命令列使用 `ChatGPT` 提供的服務

![@gpt](/image/start/other-gpt.cn.webp)
:::
::::

## 作為 Shell 的工具庫

`x-cmd` 可用作 `POSIX shell` 的工具庫，提供現代腳本重要但欠缺的功能：

- 採用 `x jq` 和 `x yq` 模組自動下載 `jq`、`yq`，以對環境影響最小的情況下處理從 Web API 獲取的 json/yml 數據
- 採用 `x ui` 模組提供的交互式 Terminal UI 部件，以最小依賴增強腳本交互體驗

::: warning v1 前不建議作為庫使用
- **當前開發重點是應用模組**。打算快速積累應用模組實踐經驗，理清需求和設計要素平衡，不斷打磨 `x-cmd` 作為庫的接口和設計
- **v1 之前不保證庫的向前兼容性**。雖然會盡量保證文檔中已公開模組的向前兼容性，但最終為保證 `v1` 簡潔和用户體驗，會不斷精簡和調整庫接口
- 還在實踐中摸索在多種 `POSIX shell` 上最佳庫函數的調用方式，將基於性能、當前主流硬件性能、使用場景等因素做平衡性調整
:::

## x-cmd 與原生命令

對於傳統命令工具和原生命令（如 `ping`），`x-cmd` 對應的模組並非替代關係，而是**增強**，就像鋼鐵俠與託尼：

- `x-cmd` 模組專注於提升原生命令常用功能（約佔 20%）的使用體驗，不會（也不需要）封裝原生命令的所有功能
- 系統級安裝的原生命令通常優先考慮**穩定性**，`x-cmd` 模組更側重提供便捷的**交互和用户體驗**
- 對於原生命令不方便集成的功能，`x-cmd` 能以 `shell` 腳本優勢，按需下載第三方軟件工具並擴展其功能

以 `x docker` 模組為例：
- `x docker` 命令可以執行所有 `docker` 子命令，模組增強主要聚焦於鏡像、容器、網絡和日誌等常用功能
- `x docker` 提供更豐富的可視化增強，如 `x docker ps` 通過交互式 APP 在命令列查看和管理 `docker` 容器
- 常用命令有更短的別名，例如 `x docker` 可簡寫為 `xd`、`x docker image` 可簡寫為 `xd img`

## 安全與隱私

::::ul
:::li 代碼公開透明
使用 `shell` 和 `awk` 實現，每一行代碼都可以被審查和驗證
:::

:::li 包來源可靠
pkg 體系的包由 `x-cmd` 團隊從官方源確認，並經過轉包處理，最大限度減少潛在安全問題
:::

:::li 優先使用 Container 沙盒
優先選擇將應用和服務隔離在沙盒環境中，減少風險並增強安全性
:::

:::li 安全的權限控制
優先選擇使用如 `Deno`、`WASM` 等內建權限控制機制的技術，保障執行環境安全性
:::

:::li 最小化數據共享
設計的服務在收集、傳輸和處理數據時，僅限於使用和共享絕對必要的信息。例如使用 MAC 地址查詢服務時，僅上傳設備 MAC 地址的前十位
:::
::::

## 最後

`x-cmd` 團隊以 `Unix` 哲學為指導，目標是將 `x-cmd` 打造成安全、透明、強大且有趣的工具集合。

`x-cmd` 起始於 `bash`，以 `shawk` 成形，並與現代化腳本生態、開源二進制工具、雲服務、AI/LLM 水乳交融。立足 `Unix/POSIX` 環境，`x-cmd` 終將成為開源自由開發者的無限手套，集眾智於股掌，為想像力和創造力披荊斬棘，開拓無限可能。

- 快速安裝: `eval "$(curl https://get.x-cmd.com)"`
- 更詳細的安裝介紹: [start/install](/start/.md)
- 期待在 `Github` 上星標或向朋友推薦 `x-cmd`
