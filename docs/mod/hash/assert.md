---
url: /mod/hash/assert.md
---
# x hash assert

驗證文件哈希與預期值（從長度自動檢測算法）。通過日誌輸出顯示匹配/不匹配。匹配返回 0，不匹配返回 1。"verify" 是 "assert" 的別名。

## Usage

```sh
x hash assert|verify <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 文件路徑 |
| `#2` | 預期的哈希值（32/64/128 字符對應 MD5/SHA256/SHA512） |
