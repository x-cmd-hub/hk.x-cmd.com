---
url: /mod/humantime/fromsec.md
---
# x humantime fromsec

將秒數轉為可讀時間格式（如 3600 → 1h）

## Examples

示例: 3600秒轉為 1h

```sh
x humantime fromsec 3600
```

示例: 3661.5秒轉為 1h1m1.5s

```sh
x humantime fromsec 3661.5
```

## Usage

```sh
x humantime fromsec <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 秒數（支持小數，如 3661.5） |
