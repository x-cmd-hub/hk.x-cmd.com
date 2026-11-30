---
url: /mod/keyring.md
---
# x keyring

系統級加密的本地 note:把密鑰 / 憑證 / 關鍵信息(API token / SSH 私鑰 / DB 密碼 / TLS 證書 / 服務賬號 / 任何不想明文落盤的敏感數據)存入 OS 原生加密憑證庫(macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager),受系統級安全保護,本機落盤加密。跨 shell、跨 session 取用,不進 .env / 不進 shell history。每條目 namespace 默認 x-cmd-&lt;UID&gt;。要每訪問鑑權 / 網絡授權 / 跨設備同步,走 op/bw/vault。


::: tip
使用範圍:本機 + 系統級加密 + 落盤 = 小型加密 note。合適:任何你不想明文存的東西 — API token / SSH 私鑰 / DB 密碼 / recovery code / TLS 客户端證書 / 服務賬號。不合適:每訪問鑑權 / 網絡授權(`op/bw/vault`)/跨設備同步(iCloud Keychain 走 `cget/cset/cls`,或換工具)。
:::

::: tip
UID 命名空間:`--ns` 默認 x-cmd-&lt;UID&gt;。同一 UID 多個腳本寫同一個 service 會覆蓋(後寫贏)。多腳本獨立,各自分 `--ns deploy-bot` / `--ns ci-runner`。
:::

::: tip
`set` 密碼輸入:推薦 `printf '%s' "$pw" | x keyring set ...`(不要 `echo`,帶尾換行),或 tty 靜默提示。空密碼拒。
:::

::: tip
同 UID 腳本能 dump 你所有條目:macOS `security find-generic-password -w` / Linux `secret-tool search` + DBus / Windows `CredEnumerate`。x keyring 不擋這層 —— OS 三都這模型。關鍵條目別放 OS keychain,真·高敏走 op/bw/vault。
:::

::: tip
`lock` / `unlock` 僅 macOS 真鎖;其它 OS 由 daemon / login session 管理,無 CLI 接口。**核心流程是落盤加密,lock/unlock 是備用**。
:::


## Examples

落盤:把 token / 私鑰 / 關鍵信息存進 OS keychain 的 (github, alice) 條目裏

```sh
x keyring set github alice
```

取用:$(x keyring get github alice) 在腳本里直接拿到密碼

```sh
x keyring get github alice
```

腳本用法:從 stdin 喂密碼到 keychain,不在 shell history 留痕

```sh
printf '%s' "$pw" | x keyring set github alice
```

審計:看自己落盤了哪些條目

```sh
x keyring ls
```

備用:macOS 真鎖 keychain;Linux / Windows 是 daemon-managed,no-op + 提示

```sh
x keyring lock
```

iCloud Keychain(macOS):跟 `set` 一樣,但同步到 Apple 設備

```sh
x keyring cset github alice
```

後端切換:Linux 下用 SecretService / KWallet,macOS 下用 Keychain

```sh
x keyring backend set secret_service
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x keyring get](/mod/keyring/get.md) | 從 keychain 取已落盤的密碼 |
| [x keyring get_](/mod/keyring/get_.md) | get 的腳本變體 — 寫到變量,適合在腳本里 round-trip 不丟尾字節 |
| [x keyring set](/mod/keyring/set.md) | 把密碼寫到 keychain:namespace 默認 x-cmd-&lt;UID&gt;。管道喂密碼(或 tty 靜默提示) |
| [x keyring ls](/mod/keyring/ls.md) | 列條目(默認只看當前 UID 自己的);輸出 service&lt;TAB&gt;namespace |
| [x keyring rm](/mod/keyring/rm.md) | 刪除條目 |
| [x keyring lock](/mod/keyring/lock.md) | 備用,macOS 真鎖;其它 OS no-op + 提示 |
| [x keyring unlock](/mod/keyring/unlock.md) | 備用,macOS 真解鎖;其它 OS no-op + 提示(daemon-managed) |
| [x keyring cget](/mod/keyring/cget.md) | iCloud Keychain 取(macOS-only;`c` = cloud)—— 不走 login keychain,跨 Apple 設備同步 |
| [x keyring cget_](/mod/keyring/cget_.md) | cget 的腳本變體 — iCloud Keychain 取到變量,適合腳本 round-trip |
| [x keyring cset](/mod/keyring/cset.md) | iCloud Keychain 寫(macOS-only)—— 同步到 Apple 設備 |
| [x keyring cls](/mod/keyring/cls.md) | iCloud Keychain 列(macOS-only) |
| [x keyring crm](/mod/keyring/crm.md) | iCloud Keychain 刪除(macOS-only) |
| [x keyring backend](/mod/keyring/backend.md) | 切換 / 查詢 OS 後端(keychain / secret_service / kwallet / windows / null) |
