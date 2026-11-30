---
url: /mod/ossinsight/pr.md
---
# x ossinsight pr

獲取倉庫 PR 創建者數據

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | 獲取 PR 創建者列表 |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | 獲取 PR 創建者國家分佈 |
| [x ossinsight pr history](#x-ossinsight-pr-history) | 獲取 PR 創建歷史趨勢 |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | 獲取 PR 創建者組織分佈 |


### x ossinsight pr ls

獲取 PR 創建者列表


- **Examples**:

獲取 PR 創建者列表

```sh
x ossinsight pr ls <owner/repo>
```

按 30 天週期獲取

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

以 CSV 格式獲取

```sh
x ossinsight pr ls <owner/repo> --csv
```

以 JSON 格式獲取

```sh
x ossinsight pr ls <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

獲取 PR 創建者國家分佈


- **Examples**:

獲取 PR 創建者國家分佈

```sh
x ossinsight pr countries <owner/repo>
```

以 JSON 格式獲取

```sh
x ossinsight pr countries <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

獲取 PR 創建歷史趨勢


- **Examples**:

獲取 PR 創建歷史趨勢

```sh
x ossinsight pr history <owner/repo>
```

以 JSON 格式獲取

```sh
x ossinsight pr history <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

獲取 PR 創建者組織分佈


- **Examples**:

獲取 PR 創建者組織分佈

```sh
x ossinsight pr orgs <owner/repo>
```

以 JSON 格式獲取

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr orgs
```