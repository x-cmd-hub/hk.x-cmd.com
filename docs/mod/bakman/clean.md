---
url: /mod/bakman/clean.md
---
# x bakman clean

清理舊備份，保留指定數量的最新備份

## Examples

示例: 保留5個最新備份（默認）

```sh
x bakman clean /path/to/config.json
```

示例: 自定義保留10個最新備份

```sh
x bakman clean /path/to/config.json 10
```

## Usage

```sh
x bakman clean <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要清理備份的文件路徑 |
| `#2` | 要保留的備份數量（默認：5） |
