---
url: /mod/ossinsight/issue.md
---
# x ossinsight issue

獲取倉庫 Issue 創建者數據

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | 獲取 Issue 創建者列表 |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | 獲取 Issue 創建者國家分佈 |
| [x ossinsight issue history](#x-ossinsight-issue-history) | 獲取 Issue 創建歷史趨勢 |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | 獲取 Issue 創建者組織分佈 |


### x ossinsight issue ls

獲取 Issue 創建者列表


- **Examples**:

獲取 Issue 創建者列表

```sh
x ossinsight issue ls <owner/repo>
```

按 30 天週期獲取

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

以 CSV 格式獲取

```sh
x ossinsight issue ls <owner/repo> --csv
```

以 JSON 格式獲取

```sh
x ossinsight issue ls <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

獲取 Issue 創建者國家分佈


- **Examples**:

獲取 Issue 創建者國家分佈

```sh
x ossinsight issue countries <owner/repo>
```

以 JSON 格式獲取

```sh
x ossinsight issue countries <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

獲取 Issue 創建歷史趨勢


- **Examples**:

獲取 Issue 創建歷史趨勢

```sh
x ossinsight issue history <owner/repo>
```

以 JSON 格式獲取

```sh
x ossinsight issue history <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

獲取 Issue 創建者組織分佈


- **Examples**:

獲取 Issue 創建者組織分佈

```sh
x ossinsight issue orgs <owner/repo>
```

以 JSON 格式獲取

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue orgs
```