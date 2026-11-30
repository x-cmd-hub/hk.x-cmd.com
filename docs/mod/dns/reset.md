---
url: /mod/dns/reset.md
---
# x dns reset

還原 DNS 為自動 / DHCP 默認值（無 target 時系統級；有 target 時針對該 target）


::: tip 清除手動設置的 DNS，恢復從 DHCP / Router 接收的 DNS。
無 target 時系統級還原，有 target 時只還原該 target。
:::


## Usage

```sh
x dns reset
```