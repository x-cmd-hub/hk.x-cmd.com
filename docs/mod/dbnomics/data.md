---
url: /mod/dbnomics/data.md
---
# x dbnomics data

直接獲取單條時間序列的觀測數據


::: tip
只支持單序列。多序列請用 align 子命令。
:::

::: tip
不帶格式選項時，交互終端下以 csv app 瀏覽，管道或重定向則以 TSV 輸出。
:::

::: tip
支持別名: 不含 / 的 ID 先匹配動態別名，再查預置 alias 表。詳見 x dbnomics --help
:::


## Examples

獲取中國 GDP 增長率，交互終端以 csv app 瀏覽，管道則以 TSV 輸出

```sh
x dbnomics data imf.cn.gdp.growth
```

CSV 格式: 美國GDP，適合資料庫導入、表格軟件或腳本處理

```sh
x dbnomics data --csv imf.us.gdp
```

TSV 格式: 泰國GDP增長率，適合管道和 awk/grep 處理

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

JSON 格式: 印度人均GDP，返回完整 API 響應，適合程序處理

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] 韓國失業率

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] 日本通脹率

```sh
x dbnomics data imf.jp.inflation
```

[IMF] 美國核心通脹率（剔除食品能源）

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] 美國產出缺口

```sh
x dbnomics data imf.us.output.gap
```

[IMF] 美國政府債務率（% GDP）

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] 日本政府收入佔 GDP%

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] 德國政府支出佔 GDP%

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] 美國政府淨借貸佔 GDP%

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] 美國就業人口（百萬）

```sh
x dbnomics data imf.us.employment
```

[IMF] 中國人口（百萬）

```sh
x dbnomics data imf.cn.population
```

[IMF] 日本國民儲蓄率（% GDP）

```sh
x dbnomics data imf.jp.savings
```

[IMF] 韓國投資率（% GDP）

```sh
x dbnomics data imf.kr.investment
```

[IMF] 德國經常賬户餘額（% GDP）

```sh
x dbnomics data imf.de.ca
```

[IMF] 美國出口增長率

```sh
x dbnomics data imf.us.exports
```

[IMF] 中國進口增長率

```sh
x dbnomics data imf.cn.imports
```

[IMF] 美國商品出口增長率

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] 美國 GDP 平減指數

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] 中國佔世界 GDP 比重（PPP）

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] 美國實際人均 PPP GDP（2017 國際元）

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] 美國政府淨債務率（% GDP）

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] 美國政府財政餘額（% GDP）

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] 美國核心 CPI 指數（水平值）

```sh
x dbnomics data imf.us.cpi.core
```

[BIS匯率] EUR/USD 匯率

```sh
x dbnomics data bis.eur
```

[BIS匯率] CNY/USD 匯率

```sh
x dbnomics data bis.cny
```

[BIS利率] 美聯儲政策利率

```sh
x dbnomics data bis.rate.us
```

[BIS利率] ECB 政策利率

```sh
x dbnomics data bis.rate.eu
```

[BIS利率] 日本央行政策利率

```sh
x dbnomics data bis.rate.jp
```

[BLS] 美國 CPI 月度

```sh
x dbnomics data bls.cpi
```

[BLS] 美國失業率月度

```sh
x dbnomics data bls.unemployment
```

[BLS] 美國非農就業月度

```sh
x dbnomics data bls.payrolls
```

[FED] 美國 10 年期國債收益率

```sh
x dbnomics data fed.10y
```

[FED] 美國 2 年期國債收益率

```sh
x dbnomics data fed.2y
```

[WB] 黃金價格年度

```sh
x dbnomics data wb.gold
```

[WB] 原油價格年度

```sh
x dbnomics data wb.oil
```

[WB] 銅價格年度

```sh
x dbnomics data wb.copper
```

[完整ID] 韓國 GDP

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## Usage

```sh
x dbnomics data [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 序列 ID 或別名（單序列） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | CSV 格式輸出 |
| `--tsv` | TSV 格式輸出 |
| `--json` | JSON 格式輸出 |
| `--raw` | 原始 API JSON 響應 |
| `--limit` | 返回觀測值數量 |
| `--offset` | 跳過的觀測值數量 |
