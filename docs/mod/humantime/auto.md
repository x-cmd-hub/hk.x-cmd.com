---
url: /mod/humantime/auto.md
---
# x humantime auto

自動識別輸入類型並轉換（默認子命令）

## Examples

示例: 整數自動轉為 1h

```sh
x humantime 3600
```

示例: 字符串自動轉為 9000秒

```sh
x humantime 2h30m
```

## Usage

```sh
x humantime auto <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 時間值（整數轉為可讀格式，字符串轉為秒數） |
