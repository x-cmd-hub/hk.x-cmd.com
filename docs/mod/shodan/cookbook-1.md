---
url: /mod/shodan/cookbook-1.md
---

# x shodan - Shodan 命令列接口

`x shodan` 是一個基於 `x-cmd` 的 Shodan 命令列接口，它允許你方便地使用 Shodan API 來搜索和分析網絡信息。  它主要使用 posix shell, awk 和 curl 來實現。

## 初始化配置和 API 密鑰

在開始使用 `x shodan` 之前，你需要一個 Shodan API 密鑰。 你可以在 [Shodan 官網](https://account.shodan.io/) 獲取你的 API 密鑰。

獲取密鑰後，你可以通過兩種方式進行初始化配置：

**方法一：交互式初始化**

運行 `x shodan init` 命令，程序會引導你輸入 API 密鑰並將其保存到本地配置文件中。

```bash
x shodan init
```

**方法二：命令列配置**

使用 `--cfg` 參數直接指定 API 密鑰：

```bash
x shodan --cfg key=<你的 API 密鑰>
```

你也可以使用 `--cfg` 參數配置代理：

```bash
x shodan --cfg proxy=<你的代理地址>
```

查看當前配置：

```bash
x shodan --cfg cat
```

## 主要功能

`x shodan` 提供了豐富的功能，涵蓋了 Shodan API 的大部分功能，包括但不限於：

### 搜索主機信息

使用 `host` 命令搜索主機信息，你可以指定各種搜索條件：

```bash
x shodan host <搜索關鍵詞>
```

例如，搜索所有開放 22 端口的主機：

```bash
x shodan host port:22
```

使用 `--|search` 命令作為 `x shodan host search` 的簡寫：

```bash
x shodan --|search port:22
```

你可以使用 `--facet` 參數指定需要獲取摘要信息的屬性：

```bash
x shodan --|search --facet country,os port:22
```

列出所有搜索維度：

```bash
x shodan --|search facet
```

列出所有搜索時可過濾的選項：

```bash
x shodan --|search filter
```

### 獲取當前 IP 地址

使用 `ip` 或 `myip` 命令獲取當前主機的外部 IP 地址：

```bash
x shodan ip
```

### 查詢網絡資料庫 (InternetDB)

使用 `idb` 或 `internetdb` 命令查詢 Shodan 網絡資料庫中給定 IP 地址的信息：

```bash
x shodan idb <IP 地址>  # 例如：x shodan idb 8.8.8.8
```

如果不提供 IP 地址，程序將自動使用 `x shodan ip` 獲取當前主機的外部 IP 並進行查詢。

### DNS 查詢

使用 `dns` 命令查詢域名對應的 IP 地址：

```bash
x shodan dns res <域名>  # 例如：x shodan dns res google.com
```

### 使用 DuckDuckGo 搜索 Shodan

`x shodan` 提供了兩個快捷命令，使用 DuckDuckGo 搜索 Shodan 官網信息：

- `x shodan :|ddgo <關鍵詞>`: 在 Shodan 官網搜索相關信息。
- `x shodan ::|ddai <關鍵詞>`: 使用 DuckDuckGo 和 AI 模組總結 Shodan 軟件的相關內容列表。

### 其他功能

`x shodan` 還提供了許多其他功能，例如：

::::ul
:::li 掃描管理 (scan)
創建、管理和查看 Shodan 掃描任務
:::

:::li 網絡警報管理 (alert)
創建、管理和查看網絡警報
:::

:::li 趨勢分析 (trend)
查看 Shodan 歷史結果的逐月分析
:::

:::li CVE 檢查 (cve)
檢查特定產品是否存在漏洞
:::

:::li CPE 查詢 (cpe)
檢索基於指定產品的 CPE 2.3 字典
:::

:::li 地理位置信息 (geo)
從不同地理位置進行 ping 或 DNS 查詢
:::

:::li 查詢搜索 (query)
進行高級搜索查詢
:::

:::li 賬户管理 (account management)
查看賬户狀態、配置代理等
:::
::::

## 更多信息

更多詳細的使用方法和示例，請參考 `x shodan --help` 命令或訪問 [x-cmd 文檔](https://x-cmd.com/) (待補充)。

::: warning
請注意，使用 Shodan API 需要遵守其使用條款和規範
:::
