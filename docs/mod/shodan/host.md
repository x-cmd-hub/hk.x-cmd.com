---
url: /mod/shodan/host.md
---
# x shodan host

查看和搜索域名信息

## Examples

使用Shodan下載一些與蘋果公司（Apple）相關的數據(默認是 x_shodan_data.json 文件)

```sh
x shodan download --limit 10 apple
```

從下載的數據中獲取主機的端口信息，並將結果以CSV格式輸出

```sh
x shodan host csv -f x_shodan_data.json port
```

使用Shodan工具列出給定主機（8.8.8.8）的信息。

```sh
x shodan host ls 8.8.8.8
```

使用Shodan搜索baidu.com，並且通過"80"這個facet（維度）來過濾結果。

```sh
x shodan search --facet 80 baidu.com
```

回匹配查詢的結果總數和請求

```sh
x shodan host count google.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | 交互式 UI 查看域名詳細信息 |
| [x shodan host ll](#x-shodan-host-ll) | 終端表格查看域名詳細信息 |
| [x shodan host csv](#x-shodan-host-csv) | 把 json 數據轉換成 csv 格式的數據並提取相關信息 |
| [x shodan host count](#x-shodan-host-count) | 返回匹配查詢的結果總數和請求 |
| [x shodan host search](#x-shodan-host-search) | 搜索域名 |
| [x shodan host download](#x-shodan-host-download) | 下載搜索結果並將其保存在一個 JSON 文件中 |


### x shodan host ls

交互式 UI 查看域名詳細信息


- **Usage**:

```sh
x shodan host ls
```

### x shodan host ll

終端表格查看域名詳細信息


- **Usage**:

```sh
x shodan host ll
```

### x shodan host csv

把 json 數據轉換成 csv 格式的數據並提取相關信息


- **Usage**:

```sh
x shodan host csv [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | path of JSON file or path of compressed file |


### x shodan host count

返回匹配查詢的結果總數和請求


- **Usage**:

```sh
x shodan host count
```

### x shodan host search

搜索域名


- **Usage**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Shodan 搜索查詢 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--facet` | 獲取摘要信息,用逗號分隔 |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | 列出所有搜索維度 |
| [x shodan host search filter](#x-shodan-host-search-filter) | 列出所有搜索時可過濾的選項 |


### x shodan host search facet

列出所有搜索維度


- **Usage**:

```sh
x shodan host search facet
```

### x shodan host search filter

列出所有搜索時可過濾的選項


- **Usage**:

```sh
x shodan host search filter
```

### x shodan host download

下載搜索結果並將其保存在一個 JSON 文件中


- **Usage**:

```sh
x shodan host download [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 篩選條件 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--limit` | 下載的最大條數 |
| `--all` | 下載的全部 |
| `--file` | 保存數據的文件名 |
