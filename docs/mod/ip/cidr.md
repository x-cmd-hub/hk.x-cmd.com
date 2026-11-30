---
url: /mod/ip/cidr.md
---
# x ip cidr

顯示 IP 地址 CIDR 的相關信息

## Examples

顯示 192.168.1.0/24 的分類信息以及 CIDR 信息

```sh
x ip cidr 192.168.1.0/24
```

顯示 192.168.1.0/24 的分類信息以及 CIDR 信息

```sh
x ip 192.168.1.0/24
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | 詳解 RFC 3330 中定義的地址塊的使用 |
| [x ip cidr info](#x-ip-cidr-info) | 顯示 IP 地址的分類屬性以及子網地址、子網 IP 數目 |


### x ip cidr ls

詳解 RFC 3330 中定義的地址塊的使用


- **Examples**:

顯示 RFC 3330 中定義的地址塊及其用途

```sh
x ip cidr ls
```

將 RFC 3330 中定義的地址塊及其用途輸入到管道中(自動採用 tsv 格式輸出), 用 awk 打印 1和3 兩列

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

採用 csv 格式顯示 RFC 3330 中定義的地址塊及其用途

```sh
x ip cidr ls --csv
```

- **Usage**:

```sh
x ip cidr ls
```

### x ip cidr info

顯示 IP 地址的分類屬性以及子網地址、子網 IP 數目


- **Usage**:

```sh
x ip cidr info
```