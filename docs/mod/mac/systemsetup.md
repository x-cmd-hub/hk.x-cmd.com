---
url: /mod/mac/systemsetup.md
---
# x mac systemsetup

系統設置 (System Settings)

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | 顯示系統設置報告，包括當前時區、啓動磁盤、遠程訪問狀態等 |
| [x mac systemsetup time](#x-mac-systemsetup-time) | 獲取或設置系統時間 |
| [x mac systemsetup date](#x-mac-systemsetup-date) | 獲取或設置系統日期 |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | 獲取或設置當前時區 |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | 獲取或設置啓動磁盤 |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | 查詢或設置系統屬性 |


### x mac systemsetup report

顯示系統設置報告，包括當前時區、啓動磁盤、遠程訪問狀態等


- **Usage**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

獲取或設置系統時間


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | 獲取系統時間 |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | 設置系統時間 |


### x mac systemsetup time get

獲取系統時間


- **Usage**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

設置系統時間


- **Usage**:

```sh
x mac systemsetup|ss time set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 時間 (hh:mm:ss) |


### x mac systemsetup date

獲取或設置系統日期


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | 獲取系統日期 |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | 設置系統日期 |


### x mac systemsetup date get

獲取系統日期


- **Usage**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

設置系統日期


- **Usage**:

```sh
x mac systemsetup|ss date set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 日期 (mm:dd:yy) |


### x mac systemsetup timezone

獲取或設置當前時區


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | 列出系統支持的時區 |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | 獲取系統使用的時區 |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | 設置系統使用的時區 |


### x mac systemsetup timezone ls

列出系統支持的時區


- **Usage**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

獲取系統使用的時區


- **Usage**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

設置系統使用的時區


- **Usage**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 時區 |


### x mac systemsetup startupdisk

獲取或設置啓動磁盤


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | 列出所有可用的啓動磁盤 |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | 獲取系統使用的啓動磁盤路徑 |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | 設置系統使用的啓動磁盤路徑 |


### x mac systemsetup startupdisk ls

列出所有可用的啓動磁盤


- **Usage**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

獲取系統使用的啓動磁盤路徑


- **Usage**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

設置系統使用的啓動磁盤路徑


- **Usage**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 啓動磁盤路徑 |


### x mac systemsetup attr

查詢或設置系統屬性


- **Examples**:

獲取計算機進入睡眠前的空閒時間

```sh
x mac ss attr sleep
```

設置計算機進入睡眠前的空閒時間為 2 分鐘

```sh
x mac ss attr sleep 2
```

- **Usage**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 系統屬性<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | 屬性值 |
