---
url: /mod/mac/fw.md
---
# x mac fw

管理防火牆

## Examples

顯示防火牆的信息

```sh
x mac fw info
```

啓用防火牆

```sh
x mac fw enable
```

將 Raycast 應用添加到防火牆規則中

```sh
x mac fw app add /Applications/Raycast.app
```

啓用 Stealth Mode，防止主機響應 ping 和某些掃描

```sh
x mac fw stealth enable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | 顯示防火牆的信息 |
| [x mac fw enable](#x-mac-fw-enable) | 啓用防火牆 |
| [x mac fw disable](#x-mac-fw-disable) | 禁用防火牆 |
| [x mac fw blockall](#x-mac-fw-blockall) | 控制防火牆的“阻止所有連接”模式 |
| [x mac fw app](#x-mac-fw-app) | 管理防火牆中的應用程序規則 |
| [x mac fw logging](#x-mac-fw-logging) | 管理防火牆日誌記錄 |
| [x mac fw stealth](#x-mac-fw-stealth) | 管理防火牆的 Stealth Mode（隱身模式） |


### x mac fw info

顯示防火牆的信息


- **Usage**:

```sh
x mac fw info
```

### x mac fw enable

啓用防火牆


- **Usage**:

```sh
x mac fw enable
```

### x mac fw disable

禁用防火牆


- **Usage**:

```sh
x mac fw disable
```

### x mac fw blockall

控制防火牆的“阻止所有連接”模式


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | 啓用“阻止所有連接”模式，拒絕所有傳入連接 |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | 關閉“阻止所有連接”模式，允許符合規則的連接 |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | 查看當前“阻止所有連接”模式的狀態 |


### x mac fw blockall enable

啓用“阻止所有連接”模式，拒絕所有傳入連接


- **Usage**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

關閉“阻止所有連接”模式，允許符合規則的連接


- **Usage**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

查看當前“阻止所有連接”模式的狀態


- **Usage**:

```sh
x mac fw blockall status
```

### x mac fw app

管理防火牆中的應用程序規則


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | 列出受防火牆管理的應用程序 |
| [x mac fw app add](#x-mac-fw-app-add) | 添加應用到防火牆規則 |
| [x mac fw app rm](#x-mac-fw-app-rm) | 從防火牆規則中移除指定應用 |


### x mac fw app ls

列出受防火牆管理的應用程序


- **Usage**:

```sh
x mac fw app ls
```

### x mac fw app add

添加應用到防火牆規則


- **Usage**:

```sh
x mac fw app add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 應用的路徑 |


### x mac fw app rm

從防火牆規則中移除指定應用


- **Usage**:

```sh
x mac fw app rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 應用的路徑 |


### x mac fw logging

管理防火牆日誌記錄


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | 顯示當前日誌記錄狀態和選項 |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | 啓用日誌記錄 |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | 禁用日誌記錄 |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | 修改日誌記錄的選項 |


### x mac fw logging status

顯示當前日誌記錄狀態和選項


- **Usage**:

```sh
x mac fw logging status
```

### x mac fw logging enable

啓用日誌記錄


- **Usage**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

禁用日誌記錄


- **Usage**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

修改日誌記錄的選項


- **Usage**:

```sh
x mac fw logging opt <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Options for Firewall Logging<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

管理防火牆的 Stealth Mode（隱身模式）


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | 查看 Stealth Mode 的當前狀態 |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | 啓用 Stealth Mode，防止主機響應 ping 和某些掃描 |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | 禁用 Stealth Mode |


### x mac fw stealth status

查看 Stealth Mode 的當前狀態


- **Usage**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

啓用 Stealth Mode，防止主機響應 ping 和某些掃描


- **Usage**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

禁用 Stealth Mode


- **Usage**:

```sh
x mac fw stealth disable
```