---
url: /mod/mac/re.md
---
# x mac re

Apple Reminders 的 CLI


::: tip
若首次運行出現權限問題，可前往系統設置的【隱私與安全性】&gt;【自動化】，將終端（Terminal）或所使用的運行環境（如 iTerm、x、Alfred 等）勾選允許訪問“提醒事項”。
:::


## Examples

添加一個提醒事項 “Buy milk”，時間為 2025 年 6 月 25 日 18:00

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

將名稱為 “Buy milk” 的提醒事項標記為已完成

```sh
x mac re comp "Buy milk"
```

將提醒事項 “Buy milk” 修改為 “Buy milk,egg”，時間改為 2025 年 6 月 25 日 19:00

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

列出所有提醒事項

```sh
x mac re ls
```

獲取名稱為 “Buy milk” 提醒事項的詳細信息

```sh
x mac re get "Buy milk"
```

刪除名稱為 “Buy milk” 的提醒事項

```sh
x mac re rm "Buy milk"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac re ls](#x-mac-re-ls) | 列出所有提醒事項 |
| [x mac re add](#x-mac-re-add) | 添加新的提醒事項 |
| [x mac re comp](#x-mac-re-comp) | 將指定提醒事項標記為已完成 |
| [x mac re rm](#x-mac-re-rm) | 刪除指定的提醒事項 |
| [x mac re update](#x-mac-re-update) | 更新提醒事項的名稱或時間 |
| [x mac re get](#x-mac-re-get) | 獲取指定提醒事項的詳細信息 |


### x mac re ls

列出所有提醒事項


- **Usage**:

```sh
x mac re ls
```

### x mac re add

添加新的提醒事項


- **Examples**:

添加一個提醒事項 “Buy milk”，時間為 2025 年 6 月 25 日 18:00

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

- **Usage**:

```sh
x mac re add <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 事項標題 |
| `#2` | 日期（如 2025-06-24） |
| `#3` | 時間（如 09:30） |


### x mac re comp

將指定提醒事項標記為已完成


- **Examples**:

將名稱為 “Buy milk” 的提醒事項標記為已完成

```sh
x mac re comp "Buy milk"
```

- **Usage**:

```sh
x mac re comp|complete <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 事項標題 |


### x mac re rm

刪除指定的提醒事項


- **Examples**:

刪除名稱為 “Buy milk” 的提醒事項

```sh
x mac re rm "Buy milk"
```

- **Usage**:

```sh
x mac re rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 事項標題 |


### x mac re update

更新提醒事項的名稱或時間


- **Examples**:

將提醒事項 “Buy milk” 修改為 “Buy milk,egg”，時間改為 2025 年 6 月 25 日 19:00

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

- **Usage**:

```sh
x mac re update <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 原事項標題 |
| `#2` | 新事項標題 |
| `#3` | 日期和時間（如 2025-06-24 20:30） |


### x mac re get

獲取指定提醒事項的詳細信息


- **Examples**:

獲取名稱為 “Buy milk” 提醒事項的詳細信息

```sh
x mac re get "Buy milk"
```

- **Usage**:

```sh
x mac re get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 事項標題 |
