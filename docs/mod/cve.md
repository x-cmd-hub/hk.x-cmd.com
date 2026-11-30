---
url: /mod/cve.md
---
# x cve

CVE 命令列接口，由 x-cmd 驅動，通過 curl 從 x-cmd/cve 獲取 CVE 索引。


::: tip x cve                          # 瀏覽 / fzf 所有緩存的 CVE（最新優先）
- **最常用的 4 個命令：**
  ```sh
  x cve info CVE-2024-0001       # 按 id 查詢（或 `x cve 2024-0001`）
  x cve detail CVE-2024-0001     # 拉取完整上游記錄（受影響產品、CWE、參考、ADP）
  x shodan cve CVE-2024-0001     # 用 Shodan 補充：EPSS、KEV、漏洞利用、廠商公告
  ```

  詳見 &lt;https://x-cmd.com/mod/cve&gt; 與 &lt;https://x-cmd.com/mod/shodan/cve&gt;。
- 無需 API key、無需 sudo、無需後台服務。`x cve` 是輕量 shell 模組，數據來自 `github.com/x-cmd/cve/releases/download/data/` 每日發佈的 xz 壓縮 TSV。
- **`x shodan cve` 值得多一跳**——Shodan 聚合的 EPSS、KEV 列表、漏洞利用文章、廠商公告是上游 CVE 記錄本身沒有的，對於"這個漏洞是否可利用、誰受影響、補丁是什麼"特別有用。
- 第二次起即命中緩存：當年 1 天刷新一次，老年份 180 天不再拉取。
- 簡寫：`x cve 2026` 等價於 `x cve year --tsv 2026`；`x cve 2026-9999` 等價於 `x cve info CVE-2026-9999`。
- 查看完整上游記錄（受影響產品、CWE、參考、時間線、ADP），使用 `x cve detail CVE-YYYY-NNNN`。
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve info](/mod/cve/info.md) | 通過 id 查詢一條或多條 CVE 記錄（本地精簡緩存，僅快速字段） |
| [x cve detail](/mod/cve/detail.md) | 從 CVEProject/cvelistV5 拉取完整的原始記錄（受影響產品、CWE、參考鏈接、指標、時間線、ADP） |
| [x cve year](/mod/cve/year.md) | 瀏覽指定年份發佈的 CVE |
| [x cve recent](/mod/cve/recent.md) | 查看最新發布的 CVE |
| [x cve ls](/mod/cve/ls.md) | 流式輸出所有已緩存的 CVE 行。TTY 自動進入 fzf；管道輸出 TSV；若今年/去年文件超過 1 小時則自動刷新。 |
| [x cve fz](/mod/cve/fz.md) | 對所有已緩存 CVE 的交互式 fzf 選擇器 |
| [x cve update](/mod/cve/update.md) | 刷新本地 CVE 緩存（清單與全部年份文件） |
| [x cve data](/mod/cve/data.md) | 管理本地 CVE 緩存；查詢路徑、狀態、遠程地址 |
| [x cve repo](/mod/cve/repo.md) | 管理 CVEProject/cvelistV5 的完整本地克隆（舊接口） |
| [x cve --](/mod/cve/--.md) | `x cve info` 的簡寫：裸參數視為 CVE id |
