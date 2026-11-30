---
url: /mod/pkg/ll.md
---
# x pkg ll

列出元數據中所有可用的包

## Examples

列出所有可用的包

```sh
x pkg ll
```

以 CSV 格式輸出所有包

```sh
x pkg ll --csv
```

過濾匹配 'jq' 的包

```sh
x pkg ll --filter jq
```

## Usage

```sh
x pkg ll [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | 以 CSV 格式輸出包列表 |
| `--filter` | 按關鍵字過濾包列表（模糊匹配） |
