---
url: /mod/cwe.md
---
# x cwe

CWE 命令列接口，由 x-cmd 驅動，通過 curl 從 MITRE CWE 拉取數據。


::: tip
- 本地緩存無需 API key。數據直接來自公開的 MITRE CWE 目錄。
- 首次調用會下載 `2000.csv.zip`（約 640 KB）並緩存到本地。
- 目錄更新緩慢（30 天 TTL）；使用 `x cwe update` 強制刷新。
- 目錄很大（969+ 條目）——使用 `x cwe fz` 交互瀏覽，或 `x cwe ls --tsv | grep <pattern>` 腳本化處理。
- 查看完整上游記錄（描述、關聯弱點、緩解措施、後果、觀察示例），使用 `x cwe info CWE-NNN`。
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cwe info](/mod/cwe/info.md) | 通過 id 查詢一條或多條 CWE 完整記錄（描述、關聯弱點、緩解措施、後果等） |
| [x cwe ls](/mod/cwe/ls.md) | 流式輸出所有已緩存的 CWE 行。TTY 自動進入 fzf；管道輸出 TSV；若緩存超過 30 天則自動刷新。 |
| [x cwe fz](/mod/cwe/fz.md) | 對所有已緩存 CWE 的交互式 fzf 選擇器 |
| [x cwe update](/mod/cwe/update.md) | 從 MITRE 刷新本地 CWE 緩存 |
| [x cwe data](/mod/cwe/data.md) | 管理本地 CWE 緩存；查詢路徑、狀態、遠程地址 |
| [x cwe --](/mod/cwe/--.md) | `x cwe info` 的簡寫：裸參數視為 CWE id |
