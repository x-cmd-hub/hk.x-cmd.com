---
url: /mod/coin.md
---
# x coin

通過 CoinPaprika 公開 API 查看市值排名前 100 的加密貨幣行情


::: tip 行情數據來自 CoinPaprika 公開 API (無需密鑰)。
結果緩存 60 秒, 遠低於免費檔速率限制。
:::


## Examples

示例: 查看市值前 100 的加密貨幣行情

```sh
x coin
```

示例: 以交互式 app 查看行情

```sh
x coin --app
```

示例: 以 CSV 格式輸出行情

```sh
x coin --csv
```

示例: 以 JSON 格式輸出行情

```sh
x coin --json
```
## 介紹



coin 模組是由 x-cmd 團隊基於 CoinCap API 使用 Shell 與 AWK 封裝 CoinCap CLI 模組，旨在以輕便高效的方式獲取 CoinCap 平台的實時信息。



## 主要特點
- 作為 x-cmd 的模組之一，coin 模組提供開箱即用的完整功能以及友好的命令列補全。
- coin 模組在命令設計遵循 x-cmd CLI 的設計理念，從而保持與其它 x-cmd CLI 的使用一致性。
- 使用 x-cmd 的 TUI 體系，提供一致且易用的命令列交互界面。
- 結合 x-cmd 的 jo 模組 ，對返回的信息進行篩選整合後，轉換成可讀性更好的呈現方式，提升用户體驗。

## Usage

```sh
x coin
```