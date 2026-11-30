---
url: /start/integrity-guarantee.md
---

# 我們採用了 `hashsum` 進行版本代碼的完整性保證

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

這個值定義了當前版本的 sum。可以與 `$___X_CMD_ROOT_METADATA` 目錄下的 version_sum 文件進行比對。如果不一致，説明當前版本的代碼已經被篡改。

也可以直接通過 `x version verify` 來驗證當前版本的完整性。
