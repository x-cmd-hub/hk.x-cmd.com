---
url: /mod/dbnomics/cookbook-2.md
---

# x dbnomics：把找數據整理數據的活，壓縮成一行命令

你想搞清楚美國通脹到底降了沒、就業是不是在走弱。需要四個數據：CPI、失業率、職位空缺、10 年期國債。

四個數據在四個地方，四種格式，有的月度有的年度，Excel 裏 VLOOKUP 手工對齊。光是準備數據就要半小時以上。

x dbnomics 用一個 `align` 命令一次解決，並且自動對齊時間軸，不同頻率自動補齊缺失值。以前 40 分鐘整理數據，現在 30 秒。

## 快速上手

```bash
# 查單個指標
x dbnomics data bls.cpi --csv

# 多指標對齊
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# 寫進文件
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > 週報.csv
```

---

## 常見問題（FAQ）

### Q: align 和 data 有什麼區別？

`data` 用於獲取單條序列。`align` 用於同時獲取多條序列並自動對齊時間軸——不同數據源的時間粒度（月度、季度、年度）不同時，服務端自動統一併補齊缺失值。比較分析場景直接用 `align`。

### Q: 不同網站的數據，頻率不一樣怎麼辦？

align 自動處理。比如 BLS CPI 是月度，WB 黃金價格是年度，對齊後統一到月度，年度數據對應的其餘月份自動填 null。

### Q: 有哪些現成的別名可以用？

通脹（`bls.cpi`、`imf.us.inflation`）、增長（`imf.cn.gdp.growth`）、就業（`bls.unemployment`、`bls.payrolls`）、利率（`fed.10y`、`bis.rate.us`）、匯率（`bis.eur`、`bis.cny`）、大宗（`wb.gold`、`wb.oil`）、財政（`imf.us.gov.debt.gdp`）。完整列表運行 `x dbnomics alias` 查看。

### Q: 可以定時自動跑嗎？

可以。把 align 命令寫進 crontab 定時執行，結果寫入固定路徑，配合 Excel 或 Python 腳本自動生成圖表。

### Q: 怎麼找到我需要的數據？

`x dbnomics search "GDP"` 全文搜索 → `x dbnomics dataset ECB` 瀏覽數據集 → `x dbnomics series ECB MIR` 查看具體序列 → 找到確認可用的 ID 後加入腳本。
