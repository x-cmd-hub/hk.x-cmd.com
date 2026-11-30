---
url: /mod/dns/set.md
---
# x dns set

設置 DNS 服務器（無 target 時系統級；有 target 時針對該 target）


::: tip 無 target 時系統級：macOS 走 `scutil`，Windows 走所有物理網卡，
Linux 三層 fallback：NetworkManager → systemd-resolved → /etc/resolv.conf。

有 target 時 per-target：macOS 走 `networksetup`，Linux 走 `nmcli`，

Windows 走 `Set-DnsClientServerAddress`。

自動識別 IPv4 / IPv6 地址。需要 root 權限（sudo）。
:::


## Usage

```sh
x dns set [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--file` | 直接寫入 /etc/resolv.conf（僅 Linux，繞過 NetworkManager） |
| `--dry-run` | 打印將運行的命令但不執行 |
| `--no-ipv4` | 跳過 IPv4 服務器 |
| `--no-ipv6` | 跳過 IPv6 服務器 |
