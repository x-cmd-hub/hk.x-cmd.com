---
url: /mod/bwh/info.md
---
# x bwh info

查看 VPS 的詳細信息。

## Examples

獲取 VPS 信息並打印至終端

```sh
x bwh info get
```

查看正在運行的 VPS 信息

```sh
x bwh info live
```

獲取目前正在使用和可選擇安裝的 VPS 系統信息

```sh
x bwh info availableos
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | 獲取 VPS 信息 |
| [x bwh info live](#x-bwh-info-live) | 查看正在運行的 VPS 信息 |
| [x bwh info availableos](#x-bwh-info-availableos) | 獲取已安裝和可用的 VPS 系統信息 |
| [x bwh info auditlog](#x-bwh-info-auditlog) | 返回帶有 Kiwivm 中審核日誌下顯示的詳細審核日誌的數組。 |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | 當您在很短的時間內執行太多的 API 呼叫時，Kiwivm API 可能會在幾分鐘內開始刪除請求。此通話允許監視此問題。 |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | 返回一個二維陣列，其中具有 Kiwivm 中詳細統計數據的詳細用法統計信息。 |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | 檢索與服務懸掛有關的信息。 |
| [x bwh info brief](#x-bwh-info-brief) | 提供數據用量以及下次清零日期的簡短報告 |


### x bwh info get

獲取 VPS 信息


- **Usage**:

```sh
x bwh info get
```

### x bwh info live

查看正在運行的 VPS 信息


- **Usage**:

```sh
x bwh info live
```

### x bwh info availableos

獲取已安裝和可用的 VPS 系統信息


- **Usage**:

```sh
x bwh info availableos
```

### x bwh info auditlog

返回帶有 Kiwivm 中審核日誌下顯示的詳細審核日誌的數組。


- **Usage**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

當您在很短的時間內執行太多的 API 呼叫時，Kiwivm API 可能會在幾分鐘內開始刪除請求。此通話允許監視此問題。


- **Usage**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

返回一個二維陣列，其中具有 Kiwivm 中詳細統計數據的詳細用法統計信息。


- **Usage**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

檢索與服務懸掛有關的信息。


- **Usage**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

提供數據用量以及下次清零日期的簡短報告


- **Usage**:

```sh
x bwh info brief
```