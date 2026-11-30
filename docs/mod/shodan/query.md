---
url: /mod/shodan/query.md
---
# x shodan query

查詢搜索

## Examples

列出可使用的的搜索查詢條件

```sh
x shodan query ls
```

搜列出最受歡迎的標籤

```sh
x shodan query tag
```

搜索 80 相關的維度的條件

```sh
x shodan query search 80
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | 列出可使用的的搜索查詢條件 |
| [x shodan query search](#x-shodan-query-search) | 搜索已保存的搜索查詢目錄 |
| [x shodan query tag](#x-shodan-query-tag) | 搜列出最受歡迎的標籤 |


### x shodan query ls

列出可使用的的搜索查詢條件


- **Usage**:

```sh
x shodan query ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 CSV 格式輸出獲取數據 |
| `--app` | 交互式 UI 展示數據 |


### x shodan query search

搜索已保存的搜索查詢目錄


- **Usage**:

```sh
x shodan query search [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 CSV 格式輸出獲取數據 |
| `--app` | 交互式 UI 展示數據 |


### x shodan query tag

搜列出最受歡迎的標籤


- **Usage**:

```sh
x shodan query tag [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 CSV 格式輸出獲取數據 |
| `--app` | 交互式 UI 展示數據 |
