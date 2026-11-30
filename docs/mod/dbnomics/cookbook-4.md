---
url: /mod/dbnomics/cookbook-4.md
---

# Codex 獲取 IMF WEO 數據，課程論文圖表直接生成

寫經濟學論文經常需要 IMF 的 WEO 數據做圖表。過去得翻遍 IMF 官網找數據集、註冊賬號、下載 CSV、再用 Python 或 Excel 畫圖。光找到對的數據集就得花半天。

現在跟 Codex 説一句話，Codex 通過 `x dbnomics` 直接搞定。

## 快速上手

```bash
用 x dbnomics 幫我找 IMF WEO 美國 GDP 增速數據，我需要做一個時間序列圖表用於課程論文
```

Codex 會通過別名 `imf.us.gdp` 直接定位到 IMF WEO 美國 GDP 增速數據，生成一張符合學術規範的時間序列折線圖，並輸出 CSV 格式文件供你導入 Stata、R 或 Python 進行進一步分析。

## 常見問題

### Q: IMF WEO 動態別名怎麼用？

格式為 `imf.<國家代碼>.<指標後綴>`：

- `imf.us.gdp` — 美國 GDP（美元）
- `imf.us.gdp.growth` — 美國 GDP 增速（百分比變化）
- `imf.us.gdp.ppp` — 美國 PPP GDP
- `imf.cn.gdp.growth` — 中國 GDP 增速

查詢所有指標後綴：`x dbnomics code weoseries`

常用指標後綴：
- `gdp` — GDP（美元）
- `gdp.growth` — GDP 增速（%）
- `cpi` — CPI
- `inflation` — 通脹率
- `unemployment` — 失業率

### Q: 生成的圖表符合學術規範嗎？

符合。圖表會包含軸標籤、圖例、數據來源標註。告訴 Codex "用於課程論文"，Codex 會按照學術標準生成。IMF WEO 數據單位説明：persons（百萬人）、us_dollars（十億美元）、pcent_change（百分比變化）。

### Q: 數據可以導入哪些統計軟件？

CSV 文件可直接導入：
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: 直接打開

### Q: 論文引用怎麼寫？

建議引用格式："數據來源：國際貨幣基金組織（IMF），世界經濟展望（WEO）資料庫，通過 DBnomics 平台獲取。" Codex 生成的數據文件會包含完整來源信息。

### Q: 需要多國數據做面板分析怎麼辦？

告訴 Codex "我需要中國、印度、巴西、俄羅斯、南非從 2000 年到 2023 年的 GDP 增速數據用於面板迴歸"，Codex 會拉取並輸出面板格式數據。

