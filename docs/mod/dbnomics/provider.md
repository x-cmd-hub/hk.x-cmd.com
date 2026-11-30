---
url: /mod/dbnomics/provider.md
---
# x dbnomics provider

查詢數據提供者

## Examples

示例: 列出所有數據提供者

```sh
x dbnomics provider
```

示例: 限制返回 20 個提供者

```sh
x dbnomics provider --limit 20
```

示例: 獲取 ECB 提供者詳情

```sh
x dbnomics provider ECB
```

## Usage

```sh
x dbnomics provider [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--limit` | 返回項目數量 |
| `--offset` | 跳過的項目數量 |
