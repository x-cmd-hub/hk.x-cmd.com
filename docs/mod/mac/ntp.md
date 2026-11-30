---
url: /mod/mac/ntp.md
---
# x mac ntp

管理網絡時間同步（NTP）功能

## Examples

顯示當前 NTP 狀態

```sh
x mac ntp status
```

啓用網絡時間同步，使系統自動同步時間

```sh
x mac ntp enable
```

設置 NTP 服務器為 time.asia.apple.com

```sh
x mac ntp set time.asia.apple.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | 顯示當前 NTP 狀態，包括是否啓用和使用的時間服務器 |
| [x mac ntp enable](#x-mac-ntp-enable) | 啓用網絡時間同步，使系統自動同步時間 |
| [x mac ntp disable](#x-mac-ntp-disable) | 禁用網絡時間同步，停止自動同步時間 |
| [x mac ntp set](#x-mac-ntp-set) | 設置 NTP 服務器地址 |


### x mac ntp status

顯示當前 NTP 狀態，包括是否啓用和使用的時間服務器


- **Usage**:

```sh
x mac ntp status
```

### x mac ntp enable

啓用網絡時間同步，使系統自動同步時間


- **Usage**:

```sh
x mac ntp enable
```

### x mac ntp disable

禁用網絡時間同步，停止自動同步時間


- **Usage**:

```sh
x mac ntp disable
```

### x mac ntp set

設置 NTP 服務器地址


- **Usage**:

```sh
x mac ntp set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | NTP 服務器地址 |
