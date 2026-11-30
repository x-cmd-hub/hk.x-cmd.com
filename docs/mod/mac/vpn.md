---
url: /mod/mac/vpn.md
---
# x mac vpn

管理 VPN 連接

## Examples

列出所有可用的 VPN 連接

```sh
x mac vpn ls
```

啓動名為 MyVPN 的 VPN 連接

```sh
x mac vpn start MyVPN
```

斷開名為 MyVPN 的 VPN 連接

```sh
x mac vpn stop MyVPN
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | 列出當前可用的 VPN 連接 |
| [x mac vpn status](#x-mac-vpn-status) | 查看指定 VPN 連接的狀態 |
| [x mac vpn show](#x-mac-vpn-show) | 顯示指定 VPN 連接的配置信息 |
| [x mac vpn start](#x-mac-vpn-start) | 啓動指定 VPN 連接 |
| [x mac vpn stop](#x-mac-vpn-stop) | 斷開指定 VPN 連接 |


### x mac vpn ls

列出當前可用的 VPN 連接


- **Usage**:

```sh
x mac vpn ls
```

### x mac vpn status

查看指定 VPN 連接的狀態


- **Usage**:

```sh
x mac vpn status <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN 名稱 |


### x mac vpn show

顯示指定 VPN 連接的配置信息


- **Usage**:

```sh
x mac vpn show <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN 名稱 |


### x mac vpn start

啓動指定 VPN 連接


- **Usage**:

```sh
x mac vpn start <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN 名稱 |


### x mac vpn stop

斷開指定 VPN 連接


- **Usage**:

```sh
x mac vpn stop <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | VPN 名稱 |
