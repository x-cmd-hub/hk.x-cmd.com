---
url: /mod/arp.md
---
# x arp

該模組用於顯示本地系統的 ARP 緩存表，支持 CSV、TSV 和 TUI 應用三種輸出格式。

TSV/CSV 的表頭信息為: mac, ip, suspicious, if, scope, type, vendor

## Examples

等同於 'x arp --auto', 在該模式下: 若標準輸出連接到終端，則以交互模式啓動；否則以 TSV 格式輸出。

```sh
x arp
```

顯示所有的 ARP 表，包括 MAC 地址為 incomplete 的條目

```sh
x arp --all
```

不顯示 mac 地址對應的製造商或組織信息

```sh
x arp --no-vendor
```

以 CSV 格式輸出 ARP 緩存表

```sh
x arp --csv
```

以 TSV 格式輸出 ARP 緩存表

```sh
x arp --tsv
```

以 TUI 應用方式查看 ARP 緩存表

```sh
x arp --app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x arp ls](/mod/arp/ls.md) | 獲取 ARP 表 |
