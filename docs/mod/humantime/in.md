---
url: /mod/humantime/in.md
---
# x humantime in

判斷給定秒數是否在指定時間範圍內

## Examples

示例: 240秒是否在5分鐘內（是，返回0）

```sh
x humantime in 5m 240
```

示例: 批量檢查多個秒數是否都在1小時內

```sh
x humantime in 1h 3600 1800 900
```

## Usage

```sh
x humantime in <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 時間範圍（如 5m, 1h, 1d） |
| `#n` | 要檢查的秒數（可多個，全部通過才返回0） |
