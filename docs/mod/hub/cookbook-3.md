---
url: /mod/hub/cookbook-3.md
---

# hub 私有化部署

hub 是 [x-cmd](https://x-cmd.com) 的雲同步與分享服務。x-cmd 提供**私有化部署包**：把 x-hub 後端 + 前端部署到你自己的 Cloudflare 賬號，數據完全在你的 Cloudflare 賬號內（D1 / R2 / KV）。

::: info 私有化部署的優勢
- **免費額度即可跑**：Cloudflare 免費版 + R2 免費額度（10GB 存儲），個人與中小團隊日常使用足夠
- **數據在你自己賬號裏**：所有資源建在你的 CF 賬號下，控制台裏隨時可見、可管理
:::

## 一、準備工作

::::ol
:::li 有一個 Cloudflare 賬號
免費版即可。沒有的話，到 [dash.cloudflare.com](https://dash.cloudflare.com) 註冊 Cloudflare 賬號。
:::

:::li 激活 R2 存儲（一次性，約 1 分鐘）
hub 的文件都存儲在 R2 上，新賬號要先激活一次，之後不用再管：

1. 登錄 [dash.cloudflare.com](https://dash.cloudflare.com)，左側導航點 **存儲和資料庫 → R2 對象存儲**
2. 按頁面提示確認激活。——**免費額度含 10GB 存儲 + 每月 100 萬次 A 類操作，個人使用完全足夠**
:::
::::

## 二、快速開始

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip 想先審查腳本，或網絡下載不暢？
到 [Releases](https://github.com/x-cmd-hub/x-hub/releases) 手動下載對應平台的包（`vX.Y.Z_<os>_<arch>.tar.gz`），解壓後運行 `bash deploy.sh`，後續流程相同。
:::

## 三、部署後驗證

```bash
# 後端健康檢查（地址在部署完成時打印）
curl https://<worker-url>/ping
# 應返回 {"ping":"pong"}

# 前端：瀏覽器打開部署完成時打印的 Pages 地址
```

兩項檢查都通過，部署就完成了——後面的章節按需閲讀即可。

## 無法打開瀏覽器登錄？（容器 / 服務器）

正常部署會喚起瀏覽器完成cloudflare登錄授權，容器 / 虛擬機 / 服務器裏沒有瀏覽器，改用 **API Token**。

::::ol
:::li 打開令牌管理頁
登錄 [dash.cloudflare.com](https://dash.cloudflare.com) → 左側導航 **管理帳户 → 帳户 API 令牌** → 右上角 **創建令牌**。
:::

:::li 創建自定義令牌
跳過頂部的模板列表，往下翻到 **創建自定義令牌（Create Custom Token）→ 開始使用**，給令牌起個名字（如 `x-hub-deploy`）。
:::

:::li 設置權限
快速做法：權限選 **Read/Write all resources**（全量讀寫）。令牌是臨時用的，部署完成後刪除即可（見下方説明）。
:::

:::li 生成並使用 Token
創建令牌後複製 API Token（只顯示這一次），然後在容器 / 虛擬機裏：

```bash
export CLOUDFLARE_API_TOKEN=<你的token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details 高級用户：按最小權限逐條配置
不想給全量權限的話，在 Permissions 區塊按下表逐條添加（最後一條僅在使用自定義域名時需要）：

| # | 作用範圍 | 資源 | 操作 |
|---|---------|------|------|
| 1 | 帳户 | Workers Scripts | 編輯 |
| 2 | 帳户 | Workers KV Storage | 編輯 |
| 3 | 帳户 | Workers R2 Storage | 編輯 |
| 4 | 帳户 | D1 | 編輯 |
| 5 | 帳户 | Pages | 編輯 |
| 6（可選） | 區域 | Workers 路由 | 編輯 |

少任何一條，對應的部署步驟就會報權限錯誤（比如缺 D1 會建不了資料庫）。
:::

::: warning
Token 泄漏等同於賬號權限泄漏。用完可隨時回到令牌管理頁 Roll（輪換）或 Delete。
:::

## 四、自定義配置

部署前可編輯包內的 `deploy.conf`（改完重跑 `bash deploy.sh` 生效）：

| 配置項 | 默認值 | 説明 |
|--------|--------|------|
| `WORKER_NAME` | `hub` | 後端 Worker 服務名（小寫字母/數字/連字符） |
| `SHARE_DOMAIN` | 空 | 託管在 Cloudflare 的根域；留空 = 部署時詢問 |
| `PAGES_PROJECT` | 空 | 前端 Pages 項目名；留空 = 部署時詢問（默認 `x-hub-web`） |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | 每用户月流量上限（1GB） |
| `R2_BUCKET` | `x-hub-files` | R2 桶名（同名自動複用已有桶） |
| `D1_NAME` | `x-hub-db` | D1 資料庫名（同名自動複用已有庫） |

### 關於域名（SHARE_DOMAIN）

**為什麼要配置域名**：唯一影響的功能是**子域名分享**——配置後每個用户擁有 `用户名.你的域名` 形式的專屬分享主頁（如 `alice.example.com`）。這需要給 Worker 綁定 `*.域名` 的通配路由，只有託管在 Cloudflare 的自有域名才能做到，`workers.dev` 不支持。此外自有域名地址更乾淨（`api.域名` / `hub.域名`），且不依賴 `workers.dev` / `pages.dev` 這類公共域名（部分網絡環境下訪問受限）。

**沒有域名會怎麼樣**：完全可用。後端跑在 `<worker>.workers.dev`，前端跑在 `<項目名>.pages.dev`，同步、文件、路徑分享 `/s/:id` 等核心功能全部正常，僅子域名分享不可用。以後買了域名，託管到 Cloudflare 後改 `SHARE_DOMAIN` 重跑 `bash deploy.sh` 即可啓用。

**有域名**：先把域名託管到 Cloudflare（控制台 Add a Site，按提示把註冊商的 nameserver 改成 Cloudflare 分配的地址），再在 `SHARE_DOMAIN` 填根域，部署腳本會自動配置通配路由和子域地址。

## 五、升級

從 [Releases](https://github.com/x-cmd-hub/x-hub/releases) 下載新版包，解壓後進入新目錄重跑：

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # 檢測到已部署的 Worker 後選「更新代碼」即可，數據全保留
```

新目錄沒有舊配置沒關係：腳本會自動找到你賬號裏的已有部署並複用全部資源。

## 六、常見問題

:::details 前端跨域（CORS）報錯 {open}
檢查部署目錄 `wrangler.toml` 的 `ALLOWED_ORIGINS` 是否包含前端域名，缺了就補上後重跑 `bash deploy.sh`。
:::

:::details 郵件驗證鏈接 404 {open}
執行 `grep FRONT_END_URL wrangler.toml` 檢查，應為 `https://<pages-project>.pages.dev`（前端地址，不是 API 地址）；不對則改正後重跑 `bash deploy.sh`。
:::

:::details R2 報 10042 / enable R2 {open}
CF 賬號還沒激活 R2：控制台 → R2 對象存儲 → 激活後重跑部署腳本。
:::

## 支持與反饋

- 問題反饋：[Issues](https://github.com/x-cmd-hub/x-hub/issues)
- 更多文檔見部署包內 `deploy/docs/` 與 `docs/`
