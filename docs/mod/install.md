---
url: /mod/install.md
---
# x install

跨平台安裝器，查詢並安裝軟件和 skill —— 支持交互式選擇、CI/CD 自動最佳匹配、AI Agent 結構化輸出


::: tip x i 是 x install 的簡寫，功能完全一樣。
x i bun 等同於 x install bun。
:::

::: tip 探索安裝的推薦路徑：
1. x install --ls — 列出 install 模組收錄的所有軟件（支持 --tsv 輸出）
2. x install — 不加參數，打開 fzf 交互界面，搜索瀏覽所有軟件和 skill
3. x install &lt;軟件名&gt; — 列出該軟件的所有安裝方法，交互選擇
4. x install &lt;前綴&gt;/&lt;軟件名&gt; — 前綴直達，跳過選擇（如 brew/jq、best/bun）
:::

::: tip 前綴格式：包管理器/軟件名
brew/jq、apt/git、npm/express、pip/httpie、cargo/ripgrep

sys/bun — 系統包管理器

best/jq — 自動選最佳方法

skill/anthropics/pptx — 通用 skill

clawhub/skill-vetter — clawhub.ai 平台 skill
:::

::: tip 非交互安裝（CI、腳本）用 --best、--sys、--withtool：
x install --best bun — 按優先級自動選最佳方法

x install --sys bun — 用系統包管理器

x install --withtool brew bun — 用指定包管理器

x install --best --priority brew,apt bun — 自定義優先級

三個子命令都支持批量安裝和 --printcmd（只打印不執行）：

x install --best --printcmd bun vim
:::

::: tip 安裝 skill 用 skill/ 或 clawhub/ 前綴：
x install skill/anthropics/pptx

x install clawhub/skill-vetter

默認裝到全局環境。版本控制和項目隔離用 x skill：https://x-cmd.com/mod/skill
:::

::: tip claude-code、openclaw 等 AI Agent 工作流：
1. x install --search &lt;關鍵詞&gt; — 從 apt、brew、npm、skills.sh、clawhub.ai 聚合搜索
2. x install --printinfo &lt;軟件&gt; — 查看詳細信息和所有安裝方法
3. x install --best --printcmd &lt;軟件&gt; — 預覽安裝命令，確認後再執行

結果支持 --json、--tsv、--csv 輸出。
:::

::: tip claude-code、openclaw 等 AI Agent 環境探測：
x install --env — 獲取平台、架構、發行版等系統信息

x install --available-tool — 列出所有支持的包管理器

x install --available-tool --installed — 僅顯示已安裝的包管理器

兩個子命令都支持 --json、--tsv、--csv 輸出。
:::


## Examples

打開交互式界面，搜索、瀏覽並安裝軟件和 skill

```sh
x install
```

交互式選擇並安裝 bun 和 vim

```sh
x install bun vim
```

安裝 skill（skill/* 或 clawhub/* 格式）

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

自動選擇最佳方式安裝 bun

```sh
x install --best bun
```

優先使用 brew 安裝 bun，其次 xpkg

```sh
x install --best --priority brew,xpkg bun
```

使用 brew 安裝 vim 和 bun

```sh
x install --withtool brew vim bun
```

預覽安裝 bun 的最佳命令但不執行

```sh
x install --best --printcmd bun
```

預覽 brew 安裝 bun 的命令但不執行

```sh
x install --withtool brew --printcmd bun
```

打印 bun 的詳細信息和所有安裝方法

```sh
x install --printinfo bun
```

以 JSON 格式輸出 bun 信息供 AI Agent 使用

```sh
x install --printinfo --json bun
```

渲染 jq 的最新項目評分卡（流行度、最近活動、scorecard）

```sh
x install --report jq
```

同時查看 jq 的安裝方法和項目評分卡

```sh
x install --info jq
```

從多個軟件源和 skill 平台搜索

```sh
x install --search ppt
```

打印當前系統環境信息

```sh
x install --env
```

列出 install 模組收錄的所有軟件

```sh
x install --ls
```

列出當前環境支持的所有包管理器

```sh
x install --available-tool
```

更新 x install 的資源文件

```sh
x install --update
```
## 介紹



install 是用於幫助用户快速安裝各類軟件的模組。它能幫助您快速查找到適配當前系統的軟件安裝命令，並運行安裝命令安裝軟件。



該模組旨在簡化軟件安裝命令的查詢流程，使您不必在繁雜的網頁中查找軟件的安裝命令，減少在瀏覽器與開發環境之間來回切換，以便能夠更專注於開發。



## 主要特點


1. **簡單明瞭**：直接給出軟件的安裝命令和來源，不參雜其他多餘信息。
2. **快速**：安裝命令的檢索是在預定的 install 資源包中，而非通過網絡。因此，不會受制於網絡速度。
3. **全面**：對於指定軟件，會給出儘可能多的安裝方式，以儘可能滿足不同的應用場景。同時 install 資源包也會定期維護更新。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x install --ls](/mod/install/--ls.md) | 列出 install 模組收錄的所有軟件 |
| [x install --report](/mod/install/--report.md) | 渲染軟件的最新項目評分卡（流行度、最近活動、scorecard） |
| [x install --info](/mod/install/--info.md) | 同時打印軟件的安裝方法和項目評分卡 |
| [x install --fzf](/mod/install/--fzf.md) | 啓用 install 模組的 fzf 交互式 UI |
| [x install --printinfo](/mod/install/--printinfo.md) | 打印軟件的詳細信息和所有安裝方法（不執行） |
| [x install --printcmd](/mod/install/--printcmd.md) | 僅打印軟件的安裝命令（不執行） |
| [x install --available-tool](/mod/install/--available-tool.md) | 查詢當前系統支持的包管理器 |
| [x install --run](/mod/install/--run.md) | 運行安裝命令安裝軟件（默認交互式選擇） |
| [x install --best](/mod/install/--best.md) | 根據優先級自動選擇最佳安裝方法 |
| [x install --sys](/mod/install/--sys.md) | 使用系統包管理器安裝（brew、apt、dnf、apk 等） |
| [x install --withtool](/mod/install/--withtool.md) | 使用指定的包管理器安裝 |
| [x install --search](/mod/install/--search.md) | [實驗性功能] 從多個軟件源和 skill 平台聚合搜索軟件和 skill |
| [x install --env](/mod/install/--env.md) | 打印當前系統環境信息 |
| [x install --update](/mod/install/--update.md) | 更新索引信息 |
