---
url: /mod/eget.md
---
# x eget

從 GitHub/GitLab/Codeberg Release 下載並安裝預編譯二進制文件（Inspired by zyedidia/eget）；`x eget use <name>` 一鍵安裝到 ~/.local/bin，對知名項目支持裸名（如 `x eget use jq`），由 x install 資料庫補全源作者倉庫；支持通過 GHPROXY 加速 GitHub 下載；下載遇網速問題時，自動改走 x-cmd 的 eget 加速託管（保證中國區可用）。


::: tip
純 shell 重新實現，100% 兼容 zyedidia/eget CLI（inactive）。MIT License。
:::

::: tip
推薦用法：`x eget use [owner/]<repo>` —— 從官方 Release 下載並安裝到 ~/.local/bin（x-cmd 會自動把 ~/.local/bin 加入 PATH）。
:::

::: tip 裸名補全（如 `x eget use jq` → jqlang/jq）的數據來自 x install 資料庫。
這個資料庫只為方便把常用項目名映射到源作者倉庫而存在，**不構成對項目本身的推薦或安全審查** —— 安裝前請自行判斷可信度。

詳見 https://x-cmd.com/install，或 `x i` 交互查看。

如果你是項目作者，想讓自己的項目進入資料庫，可參考 https://x-cmd.com/install/submit。
:::

::: tip 多平台支持：GitHub、GitLab、Codeberg。短名 gh:/gl:/cb: 快速指定平台。
例如 x eget gl:owner/repo 從 GitLab 下載。暫不支持 Gitee（Release 下載需登錄）。
:::

::: tip
x eget 直接從作者倉庫下載，可按需獲取所有版本。x pkg 是 x-cmd 官方打包維護的穩定發行渠道，只引入經過驗證的穩定版本。
:::

::: tip
開發者按規範打包併發布到 Release，用户通過 x eget 即下即用，通過 x eget snap 即下即運行。
:::

::: tip 下載遇到網速問題時（中國區尤為常見），x-cmd 會自動改走 eget 加速託管來完成下載 —— 這是 x-cmd 的一個特色，
無需用户配置，任何網絡環境下 `x eget` 都裝得上。日誌會寫明切換原因（如 `stalled (connection too slow)`）；

不需要可用 `--no-mirror` 關閉。
:::

::: tip 不管是你自己的 ghproxy，還是上面的 eget 加速託管，都只作用於 asset 的下載；api.github.com 始終保持直連。
GitHub 下載默認帶 SHA-256 校驗，digest 直接從 api.github.com 取得、不經過任何託管 —— 因此校驗值始終可信，

能用來驗證託管下回來的 asset，保證下載的完整與安全。GitLab / Codeberg release API 無 digest 字段，這兩條鏈路

靜默跳過校驗；可用 --no-verify 關閉。
:::

::: tip GitHub API 限流（60 req/hr/IP 未認證）的規避策略：先按 `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN` → `GH_TOKEN` → `gh auth token` 順序找 token
（登錄了 gh CLI 的用户無需額外配置，自動用 5000/hr 的認證額度）；如果實在沒有 token、或者仍然被限流，就回退到抓 GitHub releases

頁面 HTML（`expanded_assets/<tag>`）來取 asset 鏈接 —— 這條路徑幾乎不限流。日常使用很少會撞上限流。

CI / 合規場景如果不想 eget 隱式讀取 `gh` 憑據，置 `EGET_NO_GH_AUTH_TOKEN=1` 即可關閉 `gh auth token` 自動查找，只用顯式 env var。
:::

::: info 環境變量 `___X_CMD_GHPROXY_ENDPOINT`：GitHub 直連慢時走代理。僅作用於 github.com 資源下載，不影響 api.github.com 與其它 forge（gitlab / codeberg）。
支持兩種寫法，自動識別：
  - 前綴型：`___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - 替換型：`___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

末尾斜槓兩種模式都會自動去掉。設置後 `x eget` / `x eget snap` 的下載鏈路均生效；下載日誌會打印 `Using GHPROXY: ...` 提示。
:::


## Examples

安裝到 ~/.local/bin（推薦用法）

```sh
x eget use fzf
```

移除 use 安裝的 binary

```sh
x eget unuse fzf
```

即下即運行，不安裝到 PATH（類似 npx）

```sh
x eget snap fzf -- --version
```

瀏覽 x install 收錄的所有可 eget 安裝的包（約 800+）

```sh
x eget ls
```

列出某倉庫的所有 release 版本

```sh
x eget ls fzf
```

原始 eget — 下載默認 binary 到當前目錄

```sh
x eget BurntSushi/ripgrep
```

原始 eget — 下載到指定目錄

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

原始 eget — 下載指定版本

```sh
x eget --tag v2.42.1 cli/cli
```

原始 eget — 交叉下載其他平台

```sh
x eget --system linux/amd64 cli/cli
```

原始 eget — 通過 URL 下載

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

原始 eget — 使用短名從 GitLab 下載

```sh
x eget gl:owner/repo
```

從 pipe 讀 release JSON，給每個 asset 打 fit 標籤

```sh
< release.json x eget classify --tsv
```

把 asset JSON 直接餵給 classify，得到帶 sha256/sig 的 fit 列表

```sh
x eget asset owner/repo --json | x eget classify --json
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x eget download](/mod/eget/download.md) | 下載並安裝 binary —— 這是 x eget 的默認行為，可省略子命令直接 `x eget <repo>` |
| [x eget snap](/mod/eget/snap.md) | 即下即運行，不安裝到 PATH；類似 npx |
| [x eget use](/mod/eget/use.md) | 安裝 binary 到 ~/.local/bin |
| [x eget unuse](/mod/eget/unuse.md) | 移除 use 安裝的 binary |
| [x eget usels](/mod/eget/usels.md) | 列出所有 use 安裝的記錄（owner/repo 與 binary 名），TSV 格式帶表頭 |
| [x eget upgrade](/mod/eget/upgrade.md) | 把 use 裝的 binary 刷新到最新 release（默認走 snap cache，重複 use 是不會自動升級的） |
| [x eget which](/mod/eget/which.md) | 查找 snap 緩存的 binary 完整路徑（不解壓、不下載，僅返回已緩存版本） |
| [x eget ls](/mod/eget/ls.md) | 不帶參數時，列出 x install 資料庫中所有可用 eget 安裝的包；帶參數時，列出倉庫的 release 版本或指定版本的 artifact |
| [x eget fit](/mod/eget/fit.md) | 按 platform/runtime slot 輸出每個槽的最佳 asset（per-slot 路由） |
| [x eget assetfit](/mod/eget/assetfit.md) | per-asset 視角 —— 每個 asset 打一個 fit 標籤（platform slot 或 runtime slot） |
| [x eget lsasset](/mod/eget/lsasset.md) | 打印 release 的 asset 列表為統一 JSON（不經選 asset 流程） |
| [x eget resolve](/mod/eget/resolve.md) | 解析匹配結果，不下載（顯示選中的 artifact、URL、版本） |
| [x eget lsassetmap](/mod/eget/lsassetmap.md) | 輸出 6 平台各自的最佳 candidate（獨立診斷工具，不影響實際下載選擇） |
| [x eget extract](/mod/eget/extract.md) | 從本地壓縮包中提取 binary |
| [x eget cache](/mod/eget/cache.md) | 統一管理 eget 緩存（原始歸檔 + 抽取後的 snap binary） |
| [x eget rate](/mod/eget/rate.md) | 查看 GitHub API 速率限制 |
| [x eget html](/mod/eget/html.md) | 通過 GitHub releases 頁面 HTML 抓取 release 信息（API 限流時的降級路徑） |
| [x eget detect-test](/mod/eget/detect-test.md) | 用 scoring 算法跑 detect（verbose 輸出每個 asset 分數），不下載 |
| [x eget detect-scoring2](/mod/eget/detect-scoring2.md) | 用 BISCORING（雙向跨平台評分）算法跑 detect，不下載；只選為當前平台設計的 asset |
| [x eget detect-orig](/mod/eget/detect-orig.md) | 用 original 算法（zyedidia/eget 風格 tier matching）跑 detect，不下載 |
| [x eget parse](/mod/eget/parse.md) | 從 stdin 讀 raw release JSON，吐出 per-asset 行（stdin-only 操作算子） |
| [x eget classify](/mod/eget/classify.md) | 從 stdin 讀 release JSON，給每個 asset 打 fit 標籤（stdin-only 操作算子） |
