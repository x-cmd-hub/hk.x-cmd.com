---
url: /start/bsd.md
---

# BSD

🎯 本文檔介紹如何在 `FreeBSD`、`OpenBSD`、`NetBSD` 等 `BSD` 系統中安裝 `x-cmd`。

:::warning
`x-cmd` 對 `BSD` 系統的支持尚在研發當中
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

狀態：能安裝成功，但部分模組無法正常運行。

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

狀態：
- 需要適配 `tar` 命令解壓問題
- OpenBSD 採用 ksh，暫時不提供庫級別支持；當前會自動下載 portable bash 作為運行時

## NetBSD

狀態：還需要準備開發環境。

## FAQ

:::details SSH 遠程投放安裝 {open}
如果你採用 ssh 遠程到目標主機，可以採用 ssh 遠程安裝方式。

基本原理是通過 scp 將 x-cmd 的 all-in-one 安裝包投送到遠程服務器的用户目錄中, 並觸發以解壓和自動配置。
:::
