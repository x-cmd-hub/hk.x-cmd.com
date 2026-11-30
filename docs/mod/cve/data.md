---
url: /mod/cve/data.md
---
# x cve data

管理本地 CVE 緩存；查詢路徑、狀態、遠程地址

## Examples

顯示緩存路徑、鏡像地址、每個年份文件的年齡

```sh
x cve data status
```

併發刷新 manifest 和所有年份文件

```sh
x cve data update
```

打印緩存根目錄

```sh
x cve data root
```

打印 fetcher 所訪問的上游基地址

```sh
x cve data base
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | 顯示緩存目錄、鏡像地址、每個年份文件的年齡（默認子命令） |
| [x cve data update](#x-cve-data-update) | 刷新 manifest 與所有年份文件（HTTP/2 併發） |
| [x cve data root](#x-cve-data-root) | 打印本地緩存根路徑 |
| [x cve data index](#x-cve-data-index) | 打印 index.tsv 的本地路徑 |
| [x cve data year](#x-cve-data-year) | 打印指定年份 cve-YYYY.tsv 的本地路徑 |
| [x cve data base](#x-cve-data-base) | 打印上游基地址（取決於 --tag / --ghproxy） |
| [x cve data ensure-index](#x-cve-data-ensure-index) | 若 index.tsv 缺失或過期則下載（1 天 TTL） |
| [x cve data ensure-year](#x-cve-data-ensure-year) | 若 cve-YYYY.tsv 缺失或過期則下載（當年 1 天 TTL，往年 30 天 TTL） |
| [x cve data ensure-years](#x-cve-data-ensure-years) | 一次 curl 調用併發下載多個年份（HTTP/2 多路複用） |
| [x cve data fetch](#x-cve-data-fetch) | 將單個 URL 下載到本地文件（高級接口） |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | 併發下載多個 URL（高級接口） |


### x cve data status

顯示緩存目錄、鏡像地址、每個年份文件的年齡（默認子命令）


- **Usage**:

```sh
x cve data status
```

### x cve data update

刷新 manifest 與所有年份文件（HTTP/2 併發）


- **Usage**:

```sh
x cve data update|refresh
```

### x cve data root

打印本地緩存根路徑


- **Usage**:

```sh
x cve data root
```

### x cve data index

打印 index.tsv 的本地路徑


- **Usage**:

```sh
x cve data index
```

### x cve data year

打印指定年份 cve-YYYY.tsv 的本地路徑


- **Usage**:

```sh
x cve data year <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 4 位年份，例如 2024 |


### x cve data base

打印上游基地址（取決於 --tag / --ghproxy）


- **Usage**:

```sh
x cve data base
```

### x cve data ensure-index

若 index.tsv 缺失或過期則下載（1 天 TTL）


- **Usage**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

若 cve-YYYY.tsv 缺失或過期則下載（當年 1 天 TTL，往年 30 天 TTL）


- **Usage**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

一次 curl 調用併發下載多個年份（HTTP/2 多路複用）


- **Usage**:

```sh
x cve data ensure-years
```

### x cve data fetch

將單個 URL 下載到本地文件（高級接口）


- **Usage**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

併發下載多個 URL（高級接口）


- **Usage**:

```sh
x cve data fetch-parallel
```