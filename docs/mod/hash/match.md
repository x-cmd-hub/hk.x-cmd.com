---
url: /mod/hash/match.md
---
# x hash match

靜默匹配文件哈希與預期值（用於腳本）。匹配返回 0，不匹配返回 1，無法識別算法返回 2。無輸出。

## Usage

```sh
x hash match <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 文件路徑 |
| `#2` | 預期的哈希值（32/64/128 字符對應 MD5/SHA256/SHA512） |
