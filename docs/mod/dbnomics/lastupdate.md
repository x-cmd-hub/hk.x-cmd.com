---
url: /mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

列出最近更新的數據集和提供者

## Examples

示例: 列出最近更新

```sh
x dbnomics lastupdate
```

示例: 限制返回 50 個數據集

```sh
x dbnomics lastupdate --datasets-limit 50
```

## Usage

```sh
x dbnomics lastupdate [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--datasets-limit` | 返回數據集數量 (最大 100) |
| `--datasets-offset` | 跳過的數據集數量 |
| `--providers-limit` | 返回提供者數量 (最大 100) |
| `--providers-offset` | 跳過的提供者數量 |
