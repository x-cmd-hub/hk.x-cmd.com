---
url: /mod/shodan/alert.md
---
# x shodan alert

網絡警報管理

## Examples

交互式 UI 查看網絡警報詳細信息

```sh
x shodan alert ls
```

終端表格查看網絡警報詳細信息

```sh
x shodan alert ll
```

根據 Alert ID 刪除警報

```sh
x shodan alert rm <alert ID>
```

把修改警報所綁定的 IP 地址改為 1.1.1.1

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

獲取一個網絡警報的詳細信息

```sh
x shodan alert info <alert ID>
```

創建一個名為 "google" 的 Shodan 警報，針對目標主機8.8.8.8。警報將在300秒後過期

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

查看可用的 觸發器名字,匹配規則和描述

```sh
x shodan alert trigger ls
```

用終端表格展示數據

```sh
x shodan alert trigger ll
```

將指定觸發器添加到指定的警報ID:&lt;Alert ID&gt; 中。該觸發器將監視目標主機 8.8.8.8 的端口 22。

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

當監視到 &lt;trigger name&gt; 的情況時觸發警報

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

從白名單中移除；重新開始為指定的觸發器接收通知

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | 交互式 UI 查看網絡警報詳細信息 |
| [x shodan alert ll](#x-shodan-alert-ll) | 終端表格查看網絡警報詳細信息 |
| [x shodan alert info](#x-shodan-alert-info) | 獲取一個網絡警報的詳細信息 |
| [x shodan alert create](#x-shodan-alert-create) | 創建一個警報來監視一個網絡範圍 |
| [x shodan alert rm](#x-shodan-alert-rm) | 刪除一個警報 |
| [x shodan alert edit](#x-shodan-alert-edit) | 編輯警報中監視的網絡. |
| [x shodan alert trigger](#x-shodan-alert-trigger) | 觸發器管理 |


### x shodan alert ls

交互式 UI 查看網絡警報詳細信息


- **Usage**:

```sh
x shodan alert ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 CSV 格式輸出獲取數據 |
| `--app` | 交互式 UI 展示數據 |


### x shodan alert ll

終端表格查看網絡警報詳細信息


- **Usage**:

```sh
x shodan alert ll
```

### x shodan alert info

獲取一個網絡警報的詳細信息


- **Usage**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 一個警報的ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 CSV 格式輸出獲取數據 |
| `--app` | 用終端表格展示數據 |


### x shodan alert create

創建一個警報來監視一個網絡範圍


- **Usage**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 警報的名稱 |
| `#2` | ip |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--expire` | 警報應保持活動狀態的秒數 |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--app` | yml 表格展示數據 |


### x shodan alert rm

刪除一個警報


- **Usage**:

```sh
x shodan alert rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 一個警報的ID |


### x shodan alert edit

編輯警報中監視的網絡.


- **Usage**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 一個警報的ID |
| `#2` | ip |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--app` | yml 表格展示數據 |


### x shodan alert trigger

觸發器管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | 加入到白名單, 忽略與觸發器匹配的指定服務 |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | 從白名單中移除；重新開始為指定的觸發器接收通知 |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | 啓用觸發器；當指定的觸發條件滿足時，接收通知 |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | 禁用觸發器；停止接收指定觸發器的通知 |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | 獲取可用觸發器列表 |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | 用終端表格展示數據 |


### x shodan alert trigger add

加入到白名單, 忽略與觸發器匹配的指定服務


- **Usage**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 一個警報的ID |
| `#2` | 觸發器名字 |
| `#3` | 指定格式為“IP:端口”的服務 (例如 "1.1.1.1:80") |


### x shodan alert trigger rm

從白名單中移除；重新開始為指定的觸發器接收通知


- **Usage**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 一個警報的ID |
| `#2` | 觸發器名字 |


### x shodan alert trigger enable

啓用觸發器；當指定的觸發條件滿足時，接收通知


- **Usage**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 一個警報的ID |
| `#2` | 觸發器名字 |


### x shodan alert trigger disable

禁用觸發器；停止接收指定觸發器的通知


- **Usage**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 一個警報的ID |
| `#2` | 觸發器名字 |


### x shodan alert trigger ls

獲取可用觸發器列表


- **Usage**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出獲取數據 |
| `--csv` | 以 CSV 格式輸出獲取數據 |
| `--app` | 交互式 UI 展示數據 |


### x shodan alert trigger ll

用終端表格展示數據


- **Usage**:

```sh
x shodan alert trigger ll
```