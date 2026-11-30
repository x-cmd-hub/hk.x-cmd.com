---
url: /mod/dbnomics/cookbook-3.md
---

# API key 都不需要，一行命令給你的 Agent 裝上經濟大腦

你在給 Agent 加經濟數據分析能力。Agent 要能回答「美聯儲降息 50bp 對新興市場匯率有什麼影響」這種問題。

你需要一個經濟數據源。幾個常見選項：

- **Bloomberg API**：一年 2 萬美元起步。數據最全，但小團隊用不起。
- **FRED API**：免費，但要填表申請 key，審批等幾天。數據以美國為主。
- **自己爬 IMF / BIS / ECB 網站**：每個平台格式不同，解析、清洗、對齊時間軸全要自己寫。

都不理想。要麼貴，要麼慢，要麼手寫一堆膠水代碼。

## DBnomics

x dbnomics 的思路不同。DBnomics 本身就是開放數據聚合平台，不設付費牆，不要求註冊，不需要 API key——96 個數據平台、4.3 萬個數據集全部開放訪問。x dbnomics 在它上面包了一層 CLI，把找數據、拉數據、對齊時間軸這些工序壓縮成一條命令。

對開發者來説，這意味着三件事。

### 不用管認證

沒有 API key 要申請，沒有 token 要刷新，沒有註冊表單要填。Agent 能跑 shell 就能拿到數據。

### 不用寫膠水代碼

輸出直接是 CSV 或 JSON，不用解析各平台各自的響應格式。多條序列時間軸不同步？`align` 自動對齊，缺值自動填 null。不用自己寫合併邏輯。

### Agent 可以自己探索數據

給 Agent 開放 `x dbnomics search` 和 `x dbnomics index ls`，它就能自己搜數據集、定位指標、拿到結果。不需要你預先枚舉所有可用指標。

Bloomberg 太貴，FRED 太慢，自爬太累。x dbnomics 填補的正是這個缺口——一個不需要鑰匙的經濟數據層。

---

## 常見問題（FAQ）

### Q: 免費？數據質量有保障嗎？

數據來自 IMF、BIS、ECB、World Bank 等官方機構，DBnomics 是全球最大的開放經濟數據聚合平台之一，被學術界和金融機構廣泛使用。x dbnomics 只做標準化和緩存，不修改原始數據。

### Q: 數據更新頻率怎樣？

取決於原始數據源。月度指標（CPI、就業）通常在發佈後 1–2 天更新，年度指標在發佈週期內更新。可用 `x dbnomics lastupdate` 查看最近更新。

### Q: 和直接用 DBnomics REST API 有什麼區別？

x dbnomics 在 API 之上做了三層封裝：

1. 別名系統——`bls.cpi` 替代 `BLS/cu/CUSR0000SA0`，Agent 更容易理解和記憶；
2. `align` 命令自動對齊多序列時間軸，不用自己寫合併邏輯；
3. 內置 1 小時緩存，相同請求不重複調遠程。

### Q: 怎麼讓 Agent 知道有哪些數據可以用？

簡單版：把 `x dbnomics alias` 的輸出放進 system prompt，Agent 看到完整別名列表就知道能查什麼。進階版：給 Agent 開放 `x dbnomics search` 和 `x dbnomics index ls`，讓它自己按需探索。
