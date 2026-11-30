---
url: /mod/mac/wifi.md
---
# x mac wifi

管理 Wi-Fi

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | 掃描所有的 wifi 接口和附近可用的 wifi |
| [x mac wifi status](#x-mac-wifi-status) | 獲取 wifi 狀態 |
| [x mac wifi enable](#x-mac-wifi-enable) | 啓用 wifi |
| [x mac wifi disable](#x-mac-wifi-disable) | 禁用 wifi |
| [x mac wifi connect](#x-mac-wifi-connect) | 連接指定 wifi |
| [x mac wifi prefer](#x-mac-wifi-prefer) | 管理首選/已被記住的 wifi |
| [x mac wifi proxy](#x-mac-wifi-proxy) | 管理 Wi-Fi 的網絡代理 |


### x mac wifi scan

掃描所有的 wifi 接口和附近可用的 wifi


- **Usage**:

```sh
x mac wifi scan
```

### x mac wifi status

獲取 wifi 狀態


- **Usage**:

```sh
x mac wifi status
```

### x mac wifi enable

啓用 wifi


- **Usage**:

```sh
x mac wifi enable
```

### x mac wifi disable

禁用 wifi


- **Usage**:

```sh
x mac wifi disable
```

### x mac wifi connect

連接指定 wifi


- **Usage**:

```sh
x mac wifi connect <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | wifi 名 |
| `#2` | wifi 密碼 |


### x mac wifi prefer

管理首選/已被記住的 wifi


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | 列出首選/已被記住的 wifi |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | 遺忘首選/已被記住的 wifi |


### x mac wifi prefer ls

列出首選/已被記住的 wifi


- **Usage**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

遺忘首選/已被記住的 wifi


- **Usage**:

```sh
x mac wifi prefer forget <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | wifi 名 |


### x mac wifi proxy

管理 Wi-Fi 的網絡代理


- **Examples**:

查看當前 Wi-Fi 網絡代理狀態

```sh
x mac wifi proxy
```

啓用 Wi-Fi 網絡代理並設置代理為 127.0.0.1:8080

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

啓用 Wi-Fi 網絡代理並設置代理為 127.0.0.1:8080

```sh
x mac wifi proxy enable 8080
```

禁用 Wi-Fi 網絡代理

```sh
x mac wifi proxy disable
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | 查看當前 Wi-Fi 網絡代理狀態 |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | 啓用 Wi-Fi 網絡代理並設置代理服務器和端口 |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | 禁用 Wi-Fi 網絡代理 |


### x mac wifi proxy status

查看當前 Wi-Fi 網絡代理狀態


- **Usage**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

啓用 Wi-Fi 網絡代理並設置代理服務器和端口


- **Usage**:

```sh
x mac wifi proxy enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 代理服務器和端口 (格式為 &lt;port&gt;, 或者 &lt;server ip&gt;:&lt;port&gt;) |


### x mac wifi proxy disable

禁用 Wi-Fi 網絡代理


- **Usage**:

```sh
x mac wifi proxy disable
```