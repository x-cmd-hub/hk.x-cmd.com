---
url: /mod/shodan/dns.md
---
# x shodan dns

DNS 查看

## Examples

獲取 shodan.io 的所有子域和其他DNS條目。

```sh
x shodan dns domain shodan.io
```

查找IP地址為  8.8.8.8 的列表定義的主機名

```sh
x shodan dns rev 8.8.8.8
```

查找提供的主機名為 google.com 和 facebook.com 的IP地址

```sh
x shodan dns res google.com facebook.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | 獲取給定域名的所有子域和其他DNS條目。每次查詢消耗1個查詢信用 |
| [x shodan dns resolve](#x-shodan-dns-resolve) | 查找提供的主機名列表的IP地址 |
| [x shodan dns reverse](#x-shodan-dns-reverse) | 查找已為給定的IP地址列表定義的主機名 |


### x shodan dns domain

獲取給定域名的所有子域和其他DNS條目。每次查詢消耗1個查詢信用


- **Usage**:

```sh
x shodan dns domain|d <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 提供一個域名 |


### x shodan dns resolve

查找提供的主機名列表的IP地址


- **Usage**:

```sh
x shodan dns resolve|res <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 提供一個或多個域名 ( ex. google.com facebook.com) |


### x shodan dns reverse

查找已為給定的IP地址列表定義的主機名


- **Usage**:

```sh
x shodan dns reverse|rev <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 提供一個或多個 IP ( ex. 8.8.8.8 1.1.1.1 ) |
