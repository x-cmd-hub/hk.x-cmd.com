---
url: /mod/shodan/cpe.md
---
# x shodan cpe

檢索基於指定產品的 CPE 2.3 字典

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | 檢索基於指定產品的 CPE 2.3 字典 |
| [x shodan cpe count](#x-shodan-cpe-count) | 查看符合條件的條目個數 |


### x shodan cpe search

檢索基於指定產品的 CPE 2.3 字典


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | 用於 CVE 信息檢索的產品名稱 |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | 結果集中要跳過的 CVE 數。（默認值為 0） |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | 單個查詢中要返回的最大 CVE 數（默認值為 1000） |


### x shodan cpe search --product

用於 CVE 信息檢索的產品名稱


- **Usage**:

```sh
x shodan cpe search --product <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 產品名稱 |


### x shodan cpe search --skip

結果集中要跳過的 CVE 數。（默認值為 0）


- **Usage**:

```sh
x shodan cpe search --skip <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 數字 |


### x shodan cpe search --limit

單個查詢中要返回的最大 CVE 數（默認值為 1000）


- **Usage**:

```sh
x shodan cpe search --limit <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 數字 |


### x shodan cpe count

查看符合條件的條目個數


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | 用於 CVE 信息檢索的產品名稱 |


### x shodan cpe count --product

用於 CVE 信息檢索的產品名稱


- **Usage**:

```sh
x shodan cpe count --product <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 產品名稱 |
