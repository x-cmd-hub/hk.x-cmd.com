---
url: /mod/dbnomics/index.md
---
# x dbnomics index

生成和查詢本地數據集索引

## Examples

示例: 從遠程下載完整數據集索引

```sh
x dbnomics index generate
```

示例: 列出所有已索引的數據集

```sh
x dbnomics index ls
```

示例: 搜索含 GDP 的數據集

```sh
x dbnomics index ls GDP
```

示例: 用 grep 過濾 Eurostat 數據集

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## Usage

```sh
x dbnomics index
```