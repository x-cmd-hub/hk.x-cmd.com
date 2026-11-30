---
url: /mod/ossinsight/collection.md
---
# x ossinsight collection

獲取 collections 數據

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | 列出所有 collections |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | 列出熱門 collections |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | 獲取 collection 倉庫排名 |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | 獲取 collection 中的倉庫列表 |


### x ossinsight collection ls

列出所有 collections


- **Examples**:

列出所有 collections（默認交互表格）

```sh
x ossinsight collection ls
```

以 CSV 格式列出 collections

```sh
x ossinsight collection ls --csv
```

以 TSV 格式列出 collections

```sh
x ossinsight collection ls --tsv
```

以 JSON 格式列出 collections

```sh
x ossinsight collection ls --json
```

以 YAML 格式列出 collections

```sh
x ossinsight collection ls --yml
```

- **Usage**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

列出熱門 collections


- **Examples**:

列出熱門 collections（默認交互表格）

```sh
x ossinsight collection hot
```

以 CSV 格式列出熱門 collections

```sh
x ossinsight collection hot --csv
```

以 JSON 格式列出熱門 collections

```sh
x ossinsight collection hot --json
```

- **Usage**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

獲取 collection 倉庫排名


- **Examples**:

按 stars 獲取 collection 排名

```sh
x ossinsight collection ranking <collection-id> --type stars
```

按 issues 獲取 collection 排名

```sh
x ossinsight collection ranking <collection-id> --type issues
```

按 prs 獲取 collection 排名

```sh
x ossinsight collection ranking <collection-id> --type prs
```

按 90 天週期獲取排名

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **Usage**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

獲取 collection 中的倉庫列表


- **Examples**:

獲取 collection 中的倉庫

```sh
x ossinsight collection repos <collection-id>
```

獲取第二頁倉庫

```sh
x ossinsight collection repos <collection-id> --page 2
```

每頁 50 條

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **Usage**:

```sh
x ossinsight collection repos
```