---
url: /mod/shodan/trend.md
---
# x shodan trend

查看 Shodan 歷史結果的逐月分析

## Examples

列出可在搜索查詢中使用的過濾器列表

```sh
x shodan trend filter
```

列出可用於獲取屬性的頂級值分佈的維度列表

```sh
x shodan trend facets
```

獲取檢索條件是 22 端口的每個月的搜索次數

```sh
x shodan trend search port:22
```

使用 Shodan 趨勢搜索，搜索在特定國家使用 Nginx 產品的情況

```sh
x shodan trend search -- product:nginx country
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | 查看 Shodan 歷史結果的逐月分析 |


### x shodan trend search

查看 Shodan 歷史結果的逐月分析


- **Usage**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--` |  |  |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | 列出可在搜索查詢中使用的過濾器列表。 |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | 列出可用於獲取屬性的頂級值分佈的維度列表。 |


### x shodan trend search filter

列出可在搜索查詢中使用的過濾器列表。


- **Usage**:

```sh
x shodan trend search filter [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |


### x shodan trend search facets

列出可用於獲取屬性的頂級值分佈的維度列表。


- **Usage**:

```sh
x shodan trend search facets [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
