---
url: /mod/mac/proxy.md
---
# x mac proxy

管理 Wi-Fi 的網絡代理（'x mac wifi proxy' 的快捷命令）

## Examples

查看當前 Wi-Fi 網絡代理狀態

```sh
m proxy
```

啓用 Wi-Fi 網絡代理並設置代理為 127.0.0.1:8080

```sh
m proxy enable 127.0.0.1:8080
```

啓用 Wi-Fi 網絡代理並設置代理為 127.0.0.1:8080

```sh
m proxy enable 8080
```

禁用 Wi-Fi 網絡代理

```sh
m proxy disable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | 查看當前 Wi-Fi 網絡代理狀態 |
| [x mac proxy enable](#x-mac-proxy-enable) | 啓用 Wi-Fi 網絡代理並設置代理服務器和端口 |
| [x mac proxy disable](#x-mac-proxy-disable) | 禁用 Wi-Fi 網絡代理 |


### x mac proxy status

查看當前 Wi-Fi 網絡代理狀態


- **Usage**:

```sh
x mac proxy status
```

### x mac proxy enable

啓用 Wi-Fi 網絡代理並設置代理服務器和端口


- **Usage**:

```sh
x mac proxy enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 代理服務器和端口 (格式為 &lt;port&gt;, 或者 &lt;server ip&gt;:&lt;port&gt;) |


### x mac proxy disable

禁用 Wi-Fi 網絡代理


- **Usage**:

```sh
x mac proxy disable
```