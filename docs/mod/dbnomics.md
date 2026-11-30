---
url: /mod/dbnomics.md
---
# x dbnomics

DBnomics 是全球最大的經濟數據聚合平台之一，涵蓋 IMF、世界銀行、歐洲央行等機構的免費數據。

本模組是 x-cmd 對 DBnomics Web API (v22) 的輕量級 CLI 封裝。


::: tip 無需認證即可使用，所有 API 請求通過 x ccmd 緩存 1 小時。
文檔: https://api.db.nomics.world/v22
:::

::: tip 探索數據的推薦路徑：
1. x dbnomics alias — 查看預置別名（us.cpi、bis.eur 等）
2. x dbnomics search &lt;關鍵詞&gt; — 全文搜索數據集
3. x dbnomics provider — 瀏覽數據提供者
4. x dbnomics dataset &lt;provider&gt; — 瀏覽具體數據集
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — 列出序列
:::

::: tip 查找完整序列 ID 的路徑:
1. x dbnomics provider — 找到 provider_code（如 IMF、BIS）
2. x dbnomics dataset &lt;provider&gt; — 找到 dataset_code（如 WEO:2024-10）
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — 找到 series_code

完整 ID 格式: provider_code/dataset_code/series_code
:::

::: tip
data 子命令只支持單序列。多序列對齊請用 align 子命令。
:::

::: tip IMF WEO 數據單位説明：persons 為百萬人、us_dollars 為十億美元、pcent_change 為百分比變化。
DBnomics API 不提供量級信息，具體量級以各數據源官方文檔為準。
:::

::: tip IMF WEO 動態別名 — imf.&lt;國家代碼&gt;.&lt;指標後綴&gt;
示例: imf.th.gdp（泰國GDP）、imf.kr.cpi（韓國CPI）、imf.cn.gdp.growth（中國GDP增長率）

查詢國家代碼: x dbnomics code region2

查詢指標後綴: x dbnomics code weoseries
:::

::: tip IMF WEO 經濟聯盟別名 — imf.&lt;聯盟代碼&gt;.&lt;指標後綴&gt;
示例: imf.eu.gdp（歐盟GDP）、imf.g7.gdp.growth（G7增長率）、imf.asean.ppp（東盟PPP）

聯盟代碼: eu(歐盟)、euro(歐元區)、g7、asean、world、advanced、emerging、latam、mideast、devasia、africa、deveur

查詢完整列表: x dbnomics code weoagg
:::

::: tip BIS 匯率動態別名 — bis.&lt;貨幣代碼&gt;（月度兑 USD 匯率）
示例: bis.eur（歐元）、bis.cny（人民幣）、bis.jpy（日元）

查詢貨幣代碼: x dbnomics code currency
:::

::: tip BIS 央行利率動態別名 — bis.rate.&lt;國家代碼&gt;（月度政策利率）
示例: bis.rate.us（美聯儲）、bis.rate.eu（ECB）、bis.rate.jp（日本央行）

查詢國家代碼: x dbnomics code cbpol
:::

::: tip 預置別名（bls.cpi、fed.10y、wb.gold 等）由 x dbnomics alias 管理。
不含 / 的 ID 先匹配動態別名，再查預置 alias 表。
:::

::: tip gov.* 指標區分絕對值與佔比：gov.revenue 為本國貨幣總量，gov.revenue.gdp 為佔 GDP%。
ppp.share 為該國佔世界 GDP 的百分比（PPP 基礎）。
:::


## Examples

獲取中國 GDP 增長率（IMF WEO 年度）

```sh
x dbnomics data imf.cn.gdp.growth
```

獲取美國 PPP GDP（購買力平價）

```sh
x dbnomics data imf.us.ppp
```

獲取美國政府債務率（% GDP）

```sh
x dbnomics data imf.us.gov.debt.gdp
```

獲取美國政府收入佔 GDP 比重

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

獲取美國核心通脹率（剔除食品能源）

```sh
x dbnomics data imf.us.core.inflation
```

獲取美國產出缺口（% 潛在 GDP）

```sh
x dbnomics data imf.us.output.gap
```

獲取日本就業人口（百萬）

```sh
x dbnomics data imf.jp.employment
```

獲取韓國國民儲蓄率（% GDP）

```sh
x dbnomics data imf.kr.savings
```

獲取德國經常賬户餘額（% GDP）

```sh
x dbnomics data imf.de.ca
```

獲取中國佔世界 GDP 比重（PPP 基礎）

```sh
x dbnomics data imf.cn.ppp.share
```

獲取美國 GDP 平減指數

```sh
x dbnomics data imf.us.gdp.deflator
```

獲取日本政府淨債務率（% GDP）

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

獲取歐盟 GDP 增長率

```sh
x dbnomics data imf.eu.gdp.growth
```

獲取 G7 通脹率

```sh
x dbnomics data imf.g7.inflation
```

獲取美國 CPI（BLS 月度）

```sh
x dbnomics data bls.cpi
```

獲取 EUR/USD 匯率

```sh
x dbnomics data bis.eur
```

獲取美聯儲政策利率

```sh
x dbnomics data bis.rate.us
```

獲取黃金價格（WB 年度）

```sh
x dbnomics data wb.gold
```

對比美/德/日 CPI（IMF WEO 年度）

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

對比美國財政收支與淨借貸（佔 GDP%）

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

對比美國國債收益率曲線

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

對比中/美/日 PPP GDP（購買力平價）

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

查看所有預置別名

```sh
x dbnomics alias
```

查看所有 IMF WEO 指標後綴

```sh
x dbnomics code weoseries
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dbnomics provider](/mod/dbnomics/provider.md) | 查詢數據提供者 |
| [x dbnomics dataset](/mod/dbnomics/dataset.md) | 查詢數據集 |
| [x dbnomics series](/mod/dbnomics/series.md) | 查詢時間序列 |
| [x dbnomics search](/mod/dbnomics/search.md) | 全文搜索數據集 |
| [x dbnomics lastupdate](/mod/dbnomics/lastupdate.md) | 列出最近更新的數據集和提供者 |
| [x dbnomics index](/mod/dbnomics/index.md) | 生成和查詢本地數據集索引 |
| [x dbnomics alias](/mod/dbnomics/alias.md) | 查看預置指標別名映射表 |
| [x dbnomics data](/mod/dbnomics/data.md) | 直接獲取單條時間序列的觀測數據 |
| [x dbnomics align](/mod/dbnomics/align.md) | 獲取多條時間序列並對齊到統一時間軸 |
| [x dbnomics code](/mod/dbnomics/code.md) | 查看代碼參考表，用於構建動態別名。詳情: x dbnomics code --help |
