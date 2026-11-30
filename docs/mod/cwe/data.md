---
url: /mod/cwe/data.md
---
# x cwe data

管理本地 CWE 緩存；查詢路徑、狀態、遠程地址

## Examples

顯示緩存路徑、鏡像地址、目錄年齡

```sh
x cwe data status
```

從 MITRE 重新下載目錄

```sh
x cwe data update
```

打印緩存根目錄

```sh
x cwe data root
```

打印 fetcher 所訪問的上游基地址

```sh
x cwe data base
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | 顯示緩存目錄、鏡像地址、目錄年齡（默認子命令） |
| [x cwe data update](#x-cwe-data-update) | 從 MITRE 刷新目錄（強制重新下載） |
| [x cwe data root](#x-cwe-data-root) | 打印本地緩存根路徑 |
| [x cwe data csv](#x-cwe-data-csv) | 打印已緩存 2000.csv 的本地路徑 |
| [x cwe data zip](#x-cwe-data-zip) | 打印已緩存 2000.csv.zip 的本地路徑 |
| [x cwe data base](#x-cwe-data-base) | 打印上游基地址（取決於 --tag） |
| [x cwe data ensure](#x-cwe-data-ensure) | 若目錄缺失或過期則下載（30 天 TTL） |
| [x cwe data fetch](#x-cwe-data-fetch) | 將單個 URL 下載到本地文件（高級接口） |


### x cwe data status

顯示緩存目錄、鏡像地址、目錄年齡（默認子命令）


- **Usage**:

```sh
x cwe data status
```

### x cwe data update

從 MITRE 刷新目錄（強制重新下載）


- **Usage**:

```sh
x cwe data update|refresh
```

### x cwe data root

打印本地緩存根路徑


- **Usage**:

```sh
x cwe data root
```

### x cwe data csv

打印已緩存 2000.csv 的本地路徑


- **Usage**:

```sh
x cwe data csv
```

### x cwe data zip

打印已緩存 2000.csv.zip 的本地路徑


- **Usage**:

```sh
x cwe data zip
```

### x cwe data base

打印上游基地址（取決於 --tag）


- **Usage**:

```sh
x cwe data base
```

### x cwe data ensure

若目錄缺失或過期則下載（30 天 TTL）


- **Usage**:

```sh
x cwe data ensure
```

### x cwe data fetch

將單個 URL 下載到本地文件（高級接口）


- **Usage**:

```sh
x cwe data fetch
```