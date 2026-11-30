---
url: /mod/ossinsight/trend.md
---
# x ossinsight trend

獲取熱門倉庫趨勢

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | 列出熱門倉庫 |


### x ossinsight trend ls

列出熱門倉庫


- **Examples**:

列出熱門倉庫（默認交互表格）

```sh
x ossinsight trend ls
```

按 7 天週期查看熱門

```sh
x ossinsight trend ls --period 7d
```

按 30 天週期查看熱門

```sh
x ossinsight trend ls --period 30d
```

篩選 Python 語言的熱門倉庫

```sh
x ossinsight trend ls --language python
```

以 CSV 格式查看熱門倉庫

```sh
x ossinsight trend ls --csv
```

以 JSON 格式查看熱門倉庫

```sh
x ossinsight trend ls --json
```

查看第二頁熱門倉庫

```sh
x ossinsight trend ls --page 2
```

- **Usage**:

```sh
x ossinsight trend ls
```