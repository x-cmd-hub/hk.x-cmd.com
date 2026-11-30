---
url: /mod/ip.md
---
# x ip

x ip 用於查詢 IP 地址信息，包括本機 IP 地址和指定 IP 地址的地理位置。

## Examples

列出本機所有的 IP 地址

```sh
x ip
```

獲取當前 IP 地址的地理位置

```sh
x ip geolite
```

獲取 IP 地址 8.8.8.8 的地理位置

```sh
x ip geolite 8.8.8.8
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ip geolite](/mod/ip/geolite.md) | 通過 ipinfo.io 網站獲取 IP 地址的地理位置 |
| [x ip ls](/mod/ip/ls.md) | 列出本機所有的 IP 地址 |
| [x ip info](/mod/ip/info.md) | 顯示 IP 地址的分類屬性 |
| [x ip c](/mod/ip/c.md) | 顯示 ifconfig, ipconfig 的相關信息 |
| [x ip a](/mod/ip/a.md) | 顯示 ip addr 的相關信息 |
| [x ip cidr](/mod/ip/cidr.md) | 顯示 IP 地址 CIDR 的相關信息 |
| [x ip iter](/mod/ip/iter.md) | 遍歷打印子網中所有的 IP |
| [x ip map](/mod/ip/map.md) | 從指定網段中找出活躍的主機IP |
| [x ip tps](/mod/ip/tps.md) | 使用 tcp 請求並行發現端口 |
