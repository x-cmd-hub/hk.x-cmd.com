---
url: /mod/shodan.md
---
# x shodan

Shodan 命令列接口由 x-cmd 驅動，主要使用 posix shell, awk 和 curl 來實現。


::: tip
- Shodan 私人令牌獲取: https://account.shodan.io/
- 交互環境中可使用 `x shodan init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x shodan --cfg key=<apikey>` 添加私人令牌
:::


## Examples

爬取IP地址為 8.8.8.8 和 1.1.1.1 的 53/dns-udp 和 443/https 端口信息

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

查找提供的主機名為 google.com 和 facebook.com 的IP地址

```sh
x shodan dns res google.com facebook.com
```

下載主機端口為 22 的信息

```sh
x shodan host download port:22
```

用瀏覽器打開 shodan 的網頁並搜索 8.8.8.8:22 相關信息

```sh
x shodan open 8.8.8.8:22
```

使用 Shodan 爬取 443 端口和 https 協議的互聯網

```sh
x shodan scan add --protocol https --port 443
```

用瀏覽器打開 shodan 的網頁並搜索 8.8.8.8:22 相關信息

```sh
x shodan open 8.8.8.8:22
```

使用Shodan搜索baidu.com，並且通過"80"這個facet（維度）來過濾結果。

```sh
x shodan search --facet 80 baidu.com
```

查找提供的主機名為 google.com 和 facebook.com 的IP地址

```sh
x shodan dns res google.com facebook.com
```

從多個地理位置對 8.8.8.8,4.4.4.4 目標主機的 ping 查詢

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

從多個地理位置對 google.com 目標主機的 dns 查詢

```sh
x shodan geo dns google.com
```

交互式 UI 查看網絡警報詳細信息

```sh
x shodan alert ls
```

用終端表格展示數據

```sh
x shodan alert trigger ll
```

將指定觸發器添加到指定的警報ID:&lt;Alert ID&gt; 中。該觸發器將監視目標主機 8.8.8.8 的端口 22。

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

使用Shodan下載一些與蘋果公司（Apple）相關的數據(默認是 x_shodan_data.json 文件)

```sh
x shodan download --limit 10 apple
```

從下載的數據中獲取主機的端口信息，並將結果以CSV格式輸出

```sh
x shodan host csv -f x_shodan_data.json port
```

列出美國上市企業

```sh
x shodan entitydb ls
```

網絡資料庫中搜索 谷歌公司的信息

```sh
x shodan entitydb search GOOGL
```

獲取檢索條件是 22 端口的每個月的搜索次數

```sh
x shodan trend search port:22
```

列出可用於獲取屬性的頂級值分佈的維度列表

```sh
x shodan trend facets
```

搜索 80 相關的維度的條件

```sh
x shodan query search 80
```

獲取當前 IP

```sh
x shodan ip
```

查看 IP 地址 8.8.8.8 連通性

```sh
x shodan ping 8.8.8.8
```
## 介紹



### 關於 shodan



Shodan 是一個搜索引擎，但它不是用來搜索網頁的，而是用來搜索連接到互聯網的設備和系統（例如計算機、服務器、路由器、網絡攝像頭、交通信號燈、智能家居設備等等）。你可以把它想像成互聯網的“谷歌”，但它針對的是設備，而不是網站。



以下是 Shodan 的一些關鍵特性：


- 它揭示了連接設備的信息。 Shodan 可以告訴你設備的位置、IP 地址、運行的操作系統、開放的端口、使用的服務，甚至是誰在運行它。
- 它可以用來發現安全漏洞。 黑客可以使用 Shodan 來尋找配置錯誤或存在已知漏洞的設備，但安全研究人員和公司也可以使用它來識別和修復他們自己系統中的漏洞。
- 它可以提供對互聯網連接趨勢的洞察力。 研究人員和企業可以使用 Shodan 來跟蹤特定類型的設備的普及程度、它們的位置以及它們是如何使用的。



shodan 官方提供了豐富的 [API](https://developer.shodan.io/api)，以及各語言的 [SDK](https://developer.shodan.io/api/clients)，非常適合二次開發使用。



## 官方提供的、採用 python 實現的 shodan cli



官方提供的 shodan cli 採用 python 實現，用户可以通過 pip 安裝，這是官方的[相關安裝介紹](https://help.shodan.io/command-line-interface/0-installation)。



x-cmd 也提供了該 pkg，用户只需要 [`x env use shodan` 或者 `x env try shodan`](https://x-cmd.com/pkg/shodan)，即可使用這個 python 版本的 `shodan`；x-cmd 會自行準備並管理所依賴的 python 環境，用户勿需自行安裝 python 環境。



### 本模組的 目標 和 優勢



本模組是使用 posix shell, awk 和 curl 來實現的 Shodan CLI；輕便（不需要 python，node 等語言運行時），實現透明，易於擴展.



藉助 x-cmd 本身豐富的模組/包生態，我們正積極嘗試將本模組與其他模組結合，以實現:


- 整合來自 OSV、CVE、CPE、CWE 等數據源
- 生成更豐富、更具交互性的 Shodan 報告
- 利用 LLM 的分析和自動化能力，幫助用户更深入地理解 Shodan 數據
- 等等 ...

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan alert](/mod/shodan/alert.md) | 網絡警報管理 |
| [x shodan dns](/mod/shodan/dns.md) | DNS 查看 |
| [x shodan entitydb](/mod/shodan/entitydb.md) | 查詢美國上市企業的信息 |
| [x shodan geo](/mod/shodan/geo.md) | 從位於不同地理區域的雲服務器發出ping命令或發送DNS請求。 |
| [x shodan trend](/mod/shodan/trend.md) | 查看 Shodan 歷史結果的逐月分析 |
| [x shodan host](/mod/shodan/host.md) | 查看和搜索域名信息 |
| [x shodan notifier](/mod/shodan/notifier.md) | 通知管理 |
| [x shodan httpheader](/mod/shodan/httpheader.md) | 獲取 shodan api 的請求頭信息 |
| [x shodan info](/mod/shodan/info.md) | 查看當前賬户的 API 使用信息 |
| [x shodan internetdb](/mod/shodan/internetdb.md) | 在 shodan 的網絡資料庫中查找給定的 IP 信息 |
| [x shodan ip](/mod/shodan/ip.md) | 獲取當前ip |
| [x shodan ping](/mod/shodan/ping.md) | 從多個地理位置運行目標主機的 ping 查詢 |
| [x shodan open](/mod/shodan/open.md) | 用瀏覽器打開 shodan 的網頁並搜索相關信息 |
| [x shodan --](/mod/shodan/--.md) | `x shodan host search` 的簡寫別名 |
| [x shodan count](/mod/shodan/count.md) | `x shodan host count` 的簡寫別名 |
| [x shodan init](/mod/shodan/init.md) | 初始化 cfg 配置 |
| [x shodan profile](/mod/shodan/profile.md) | 查看當前賬户情況 |
| [x shodan stream](/mod/shodan/stream.md) | TODO |
| [x shodan scan](/mod/shodan/scan.md) | 掃描管理 |
| [x shodan cve](/mod/shodan/cve.md) | 檢查特定特定產品是否附加了漏洞 |
| [x shodan cpe](/mod/shodan/cpe.md) | 檢索基於指定產品的 CPE 2.3 字典 |
| [x shodan query](/mod/shodan/query.md) | 查詢搜索 |
| [x shodan ddgo](/mod/shodan/ddgo.md) | 使用 DuckDuckGo 搜索 shodan 網站中的相關的信息 |
| [x shodan ddai](/mod/shodan/ddai.md) | 使用 DuckDuckGo 和 AI 模組總結篩選 shodan 軟件的相關內容列表 |
| [x shodan cfg](/mod/shodan/cfg.md) | 配置 cfg |
