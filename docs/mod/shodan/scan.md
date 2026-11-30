---
url: /mod/shodan/scan.md
---
# x shodan scan

掃描管理

## Examples

獲取所有已創建的掃描列表，並使用交互式用户界面進行顯示

```sh
x shodan scan ls
```

獲取所有已創建的掃描列表，並以終端表格的形式顯示

```sh
x shodan scan ll
```

根據給定的 ID 來獲取掃描信息

```sh
x shodan scan info <scan ID>
```

列出 Shodan 正在互聯網上爬取的所有端口

```sh
x shodan scan port
```

列出通過Shodan執行按需互聯網掃描時可以使用的所有協議

```sh
x shodan scan protocol
```

請求 Shodan 爬取IP地址為 8.8.8.8 和 1.1.1.1 的 53/dns-udp 和 443/https 端口信息

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

使用 Shodan 爬取 443 端口和 https 協議的互聯網

```sh
x shodan scan add --protocol https --port 443
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | 獲取所有已創建的掃描列表，並使用交互式用户界面進行顯示 |
| [x shodan scan ll](#x-shodan-scan-ll) | 獲取所有已創建的掃描列表，並以終端表格的形式顯示 |
| [x shodan scan port](#x-shodan-scan-port) | 列出 Shodan 正在互聯網上爬取的所有端口 |
| [x shodan scan protocol](#x-shodan-scan-protocol) | 列出通過Shodan執行按需互聯網掃描時可以使用的所有協議 |
| [x shodan scan info](#x-shodan-scan-info) | 根據給定的 ID 來獲取掃描信息 |
| [x shodan scan create](#x-shodan-scan-create) | 請求 Shodan 爬取一個 IP/網絡塊 |
| [x shodan scan add](#x-shodan-scan-add) | 使用 Shodan 爬取特定端口和協議的互聯網 |


### x shodan scan ls

獲取所有已創建的掃描列表，並使用交互式用户界面進行顯示


- **Usage**:

```sh
x shodan scan ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 CSV 格式輸出獲取數據 |
| `--app` | 交互式 UI 展示數據 |


### x shodan scan ll

獲取所有已創建的掃描列表，並以終端表格的形式顯示


- **Usage**:

```sh
x shodan scan ll
```

### x shodan scan port

列出 Shodan 正在互聯網上爬取的所有端口


- **Usage**:

```sh
x shodan scan port
```

### x shodan scan protocol

列出通過Shodan執行按需互聯網掃描時可以使用的所有協議


- **Usage**:

```sh
x shodan scan protocol
```

### x shodan scan info

根據給定的 ID 來獲取掃描信息


- **Usage**:

```sh
x shodan scan info
```

### x shodan scan create

請求 Shodan 爬取一個 IP/網絡塊


- **Usage**:

```sh
x shodan scan create <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 提供一個 IP |


### x shodan scan add

使用 Shodan 爬取特定端口和協議的互聯網


- **Usage**:

```sh
x shodan scan add [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--protocol` |  | 查詢端口的協議名稱 |
| `--port` |  | 需要爬取互聯網的端口 |
