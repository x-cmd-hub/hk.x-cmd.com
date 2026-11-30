---
url: /mod/ossinsight.md
---
# x ossinsight

ossinsight 的 CLI


::: tip OSSInsight 提供 GitHub 開源項目的分析數據。
API 基礎地址: https://api.ossinsight.io/v1
- 使用 `x ossinsight trend ls` 獲取熱門倉庫
- 使用 `x ossinsight collection ls` 列出集合
- 使用 `x ossinsight stargazer ls <repo>` 獲取關注者統計
:::


## Examples

列出所有 collections（默認交互表格）

```sh
x ossinsight collection ls
```

列出熱門 collections

```sh
x ossinsight collection hot
```

獲取 collection 倉庫排名

```sh
x ossinsight collection ranking <id> --type stars
```

獲取 collection 中的倉庫列表

```sh
x ossinsight collection repos <id>
```

列出熱門倉庫（默認交互表格）

```sh
x ossinsight trend ls
```

按 7 天週期查看熱門倉庫

```sh
x ossinsight trend ls --period 7d
```

篩選 Python 熱門倉庫

```sh
x ossinsight trend ls --language python
```

獲取倉庫關注者列表

```sh
x ossinsight stargazer ls <owner/repo>
```

獲取關注者國家分佈

```sh
x ossinsight stargazer countries <owner/repo>
```

獲取關注者歷史趨勢

```sh
x ossinsight stargazer history <owner/repo>
```

獲取關注者組織分佈

```sh
x ossinsight stargazer orgs <owner/repo>
```

獲取 Issue 創建者列表

```sh
x ossinsight issue ls <owner/repo>
```

獲取 Issue 創建者國家分佈

```sh
x ossinsight issue countries <owner/repo>
```

獲取 Issue 創建歷史趨勢

```sh
x ossinsight issue history <owner/repo>
```

獲取 Issue 創建者組織分佈

```sh
x ossinsight issue orgs <owner/repo>
```

獲取 PR 創建者列表

```sh
x ossinsight pr ls <owner/repo>
```

獲取 PR 創建者國家分佈

```sh
x ossinsight pr countries <owner/repo>
```

獲取 PR 創建歷史趨勢

```sh
x ossinsight pr history <owner/repo>
```

獲取 PR 創建者組織分佈

```sh
x ossinsight pr orgs <owner/repo>
```

查看當前配置

```sh
x ossinsight cfg ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight cfg](/mod/ossinsight/cfg.md) | 管理 ossinsight 模組配置 |
| [x ossinsight collection](/mod/ossinsight/collection.md) | 獲取 collections 數據 |
| [x ossinsight trend](/mod/ossinsight/trend.md) | 獲取熱門倉庫趨勢 |
| [x ossinsight stargazer](/mod/ossinsight/stargazer.md) | 獲取倉庫關注者數據 |
| [x ossinsight issue](/mod/ossinsight/issue.md) | 獲取倉庫 Issue 創建者數據 |
| [x ossinsight pr](/mod/ossinsight/pr.md) | 獲取倉庫 PR 創建者數據 |
