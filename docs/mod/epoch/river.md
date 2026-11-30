---
url: /mod/epoch/river.md
---
# x epoch river

時間之河上的幾個座標

## Examples

示例: 打印參考年份的 epoch 列表（TSV，pipe 時自動；TTY 自動對齊）

```sh
x epoch river
```

示例: pipe 給 column 出表（--tsv 等價於 -s $'\t'）

```sh
x epoch river | x column -t --tsv
```

## Usage

```sh
x epoch river
```