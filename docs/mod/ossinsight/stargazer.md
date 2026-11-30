---
url: /mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

獲取倉庫關注者數據

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | 獲取倉庫關注者列表 |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | 獲取倉庫關注者國家分佈 |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | 獲取倉庫關注者歷史趨勢 |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | 獲取倉庫關注者組織分佈 |


### x ossinsight stargazer ls

獲取倉庫關注者列表


- **Examples**:

獲取倉庫關注者列表

```sh
x ossinsight stargazer ls <owner/repo>
```

按 30 天週期獲取

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

以 CSV 格式獲取

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

以 JSON 格式獲取

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

獲取倉庫關注者國家分佈


- **Examples**:

獲取關注者國家分佈

```sh
x ossinsight stargazer countries <owner/repo>
```

按 7 天週期獲取

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

以 JSON 格式獲取

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

獲取倉庫關注者歷史趨勢


- **Examples**:

獲取關注者歷史趨勢

```sh
x ossinsight stargazer history <owner/repo>
```

按 30 天週期獲取

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

以 JSON 格式獲取

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

獲取倉庫關注者組織分佈


- **Examples**:

獲取關注者組織分佈

```sh
x ossinsight stargazer orgs <owner/repo>
```

獲取第二頁

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

以 JSON 格式獲取

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer orgs
```