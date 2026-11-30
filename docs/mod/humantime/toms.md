---
url: /mod/humantime/toms.md
---
# x humantime toms

將可讀時間格式轉為毫秒數（如 2h30m → 9000000）

## Examples

示例: 2小時30分鐘轉為 9000000毫秒

```sh
x humantime toms 2h30m
```

示例: 1秒轉為 1000毫秒

```sh
x humantime toms 1s
```

## Usage

```sh
x humantime toms <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 時間字符串（如 1d, 2h30m, 90s） |
