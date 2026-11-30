---
url: /mod/dbnomics/align.md
---
# x dbnomics align

獲取多條時間序列並對齊到統一時間軸


::: tip
不帶格式選項時，交互終端下以 csv app 瀏覽，管道或重定向則以 TSV 輸出。
:::

::: tip
內部使用 JSON API (align_periods=1) 實現真正對齊，缺失值填充 null。
:::

::: tip
建議同 provider 同頻率的序列一起對齊，避免大量 null。
:::

::: tip
別名和完整 ID 的查找方式詳見 x dbnomics --help
:::


## Examples

對比美/德/日 CPI，交互終端以 csv app 瀏覽，管道則以 TSV 輸出

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

CSV 格式: 對比美/中 GDP，適合資料庫導入、表格軟件或腳本處理

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

TSV 格式: 對比美國國債收益率曲線，適合管道和 awk/grep 處理

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

JSON 格式: 對比美/中/德 CPI，返回完整 API 響應，適合程序處理

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

對比美國 CPI 與 PPI（BLS 月度）

```sh
x dbnomics align bls.cpi bls.ppi
```

對比中/德/日 GDP 增長率（IMF 年度）

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

對比中/印/越 GDP 增長率（新興亞洲）

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

對比美國政府收支佔 GDP%

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

對比美/日/德政府債務率（% GDP）

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

對比美/中/印 PPP GDP（購買力平價）

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

對比美/新/韓 人均 PPP GDP

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

對比美聯儲/ECB/日本央行政策利率

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

對比美/德/法失業率

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

對比美/日/德國民儲蓄率

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

對比美/德核心通脹率

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

對比美/德/日經常賬户餘額（% GDP）

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

對比美/中/印佔世界 GDP 比重（PPP）

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

對比美國政府總債務 vs 淨債務（% GDP）

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

對比美國商品進出口增長率

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

對比 EUR/CNY/JPY 匯率走勢

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

對比黃金/原油/銅價格走勢

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

對比歐盟/美國/東盟 GDP 增長率

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

對比發達/新興經濟體通脹率

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

對比歐盟/美國/歐元區失業率

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

菲利普斯曲線: 美國通脹率 vs 失業率

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

奧肯定律: 美國 GDP 增長率 vs 失業率

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

金磚國家: 中/巴/印/俄 GDP 增長率對比

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

貝弗裏奇曲線: 美國失業率 vs 職位空缺數

```sh
x dbnomics align bls.unemployment bls.jolts
```

財政可持續: 美國債務/收入/支出佔 GDP%

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

主權債務: 歐元區意/希/西/德政府債務率

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

儲蓄投資缺口: 美國儲蓄率 vs 投資率（% GDP）

```sh
x dbnomics align imf.us.savings imf.us.investment
```

貿易動態: 美國出口 vs 進口增長率

```sh
x dbnomics align imf.us.exports imf.us.imports
```

出口競爭力: 德/中/日出口增長率對比

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

投資驅動增長: 韓國 GDP 增長 vs 投資率

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

期限溢價: 美國 10 年期 vs 30 年期國債利差

```sh
x dbnomics align fed.10y fed.30y
```

全球經濟格局: 中/美/歐/日佔世界 GDP 比重（IMF PPP）

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

跨大西洋勞動力市場: 美/英/法失業率

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

全球失衡: 美/中/德/日經常賬户餘額

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

貴金屬: 黃金 vs 白銀價格走勢

```sh
x dbnomics align wb.gold wb.silver
```

大宗商品週期: 原油 vs 銅價格走勢

```sh
x dbnomics align wb.oil wb.copper
```

美國 vs 全球: GDP 增長率對比

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

新興市場通脹: 拉美/中東/非洲對比

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

支出法GDP: 德國居民消費/固定資本形成/出口/進口，CSV 格式適合表格軟件（Eurostat年度）

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

產出法GDP: 德國各行業增加值，CSV 格式適合表格軟件（農業/工業/建築/服務等，Eurostat年度）

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

支出法GDP: 美國GDP與消費，CSV 格式適合表格軟件（OECD年度，美元）

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

支出法GDP: 中國GDP與消費，CSV 格式適合表格軟件（OECD年度，人民幣）

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

支出法GDP: 中國消費/投資/出口/進口占GDP%，CSV 格式適合表格軟件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

支出法GDP: 日本消費/投資/出口/進口占GDP%，CSV 格式適合表格軟件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

支出法GDP: 歐洲消費/投資/出口/進口占GDP%，CSV 格式適合表格軟件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

支出法GDP: 美國消費/投資/出口/進口占GDP%，CSV 格式適合表格軟件（UNCTAD年度）

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

產出法GDP: 中國採礦/服務/農業/其他佔GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

產出法GDP: 法國製造/服務/農業/其他佔GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

產出法GDP: 美國製造/服務/農業/其他佔GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

產出法GDP: 日本製造/服務/農業/其他佔GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

產出法GDP: 德國製造/服務/農業/其他佔GDP%，CSV（UNCTAD年度，之和=100%）

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## Usage

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 第一個序列 ID 或別名 |
| `#2` | 第二個序列 ID 或別名 |
| `#n` | 更多序列 ID 或別名（建議同 provider 同頻率） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | CSV 格式輸出（默認） |
| `--tsv` | TSV 格式輸出 |
| `--json` | JSON 格式輸出 |
| `--raw` | 原始 API JSON 響應 |
| `--limit` | 返回觀測值數量 |
| `--offset` | 跳過的觀測值數量 |
