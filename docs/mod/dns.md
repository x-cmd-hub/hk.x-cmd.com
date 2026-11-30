---
url: /mod/dns.md
---
# x dns

DNS（域名系統）配置管理工具。

查看當前 DNS 設置、列出可用的 DNS 服務器、

以及刷新系統上的 DNS 緩存。

## Examples

示例: 顯示當前 DNS 配置

```sh
x dns
```

示例: 查看詳細的當前 DNS 設置

```sh
x dns current
```

示例: 列出所有可用的 DNS 服務器

```sh
x dns ls
```

示例: 以 JSON 格式列出 DNS 服務器

```sh
x dns ls --json
```

示例: 管道輸出（輸出非 TTY 時自動回退為 TSV）

```sh
x dns ls | cat
```

示例: 刷新系統 DNS 緩存

```sh
x dns refresh
```

示例: 重新加載 DNS 配置（不改變配置，僅讓服務重讀）

```sh
x dns reload
```

示例: 設置系統級 DNS（默認行為；scutil / 所有網卡 / Linux 三層 fallback）

```sh
x dns set 8.8.8.8 1.1.1.1
```

示例: 給特定的 service / connection / interface 設置 DNS

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

示例: 直接寫入 /etc/resolv.conf（僅 Linux；容器、chroot 場景）

```sh
x dns set --file 8.8.8.8
```

示例: 預覽將運行的命令但不執行

```sh
x dns set --dry-run 8.8.8.8
```

示例: 還原系統級 DNS 為 DHCP

```sh
x dns reset
```

示例: 還原特定 service / connection / interface 為 DHCP

```sh
x dns reset Wi-Fi
```

示例: 將當前 DNS 狀態保存為 home-router

```sh
x dns backup home-router
```

示例: 從 home-router 備份還原 DNS

```sh
x dns restore home-router
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dns current](/mod/dns/current.md) | 查看當前 DNS 配置信息 |
| [x dns ls](/mod/dns/ls.md) | 列出可用的 DNS 服務器地址 |
| [x dns refresh](/mod/dns/refresh.md) | 刷新 DNS 響應緩存 |
| [x dns reload](/mod/dns/reload.md) | 重新加載 DNS 配置（讓服務重讀配置） |
| [x dns set](/mod/dns/set.md) | 設置 DNS 服務器（無 target 時系統級；有 target 時針對該 target） |
| [x dns reset](/mod/dns/reset.md) | 還原 DNS 為自動 / DHCP 默認值（無 target 時系統級；有 target 時針對該 target） |
| [x dns backup](/mod/dns/backup.md) | 將當前 DNS 狀態保存到命名備份 |
| [x dns restore](/mod/dns/restore.md) | 從之前的備份還原 DNS |
