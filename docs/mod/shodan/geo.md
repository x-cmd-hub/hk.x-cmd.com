---
url: /mod/shodan/geo.md
---
# x shodan geo

從位於不同地理區域的雲服務器發出ping命令或發送DNS請求。

## Examples

從雲上對 8.8.8.8 目標主機的 ping 查詢

```sh
x shodan geo ping 8.8.8.8
```

從多個地理位置對 8.8.8.8 目標主機的 ping 查詢

```sh
x shodan geo geoping 8.8.8.8
```

從雲上對 google.com 目標主機的 dns 查詢

```sh
x shodan geo dns google.com
```

從多個地理位置對 google.com 目標主機的 dns 查詢

```sh
x shodan geo dns1 google.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | 從位於不同地理位置的雲主機對目標主機進行 ping 查詢 (This API probably don't work) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | 從多個地理位置運行目標主機的 ping 查詢 |
| [x shodan geo dns](#x-shodan-geo-dns) | 在雲上運行目標主機的 dns 查詢 |
| [x shodan geo dns1](#x-shodan-geo-dns1) | 從多個地理位置運行目標主機的 dns 查詢 |


### x shodan geo ping

從位於不同地理位置的雲主機對目標主機進行 ping 查詢 (This API probably don't work)


- **Usage**:

```sh
x shodan geo ping <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

從多個地理位置運行目標主機的 ping 查詢


- **Usage**:

```sh
x shodan geo geoping <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

在雲上運行目標主機的 dns 查詢


- **Usage**:

```sh
x shodan geo dns <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | domain |


### x shodan geo dns1

從多個地理位置運行目標主機的 dns 查詢


- **Usage**:

```sh
x shodan geo dns1 <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | domain |
