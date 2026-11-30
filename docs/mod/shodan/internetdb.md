---
url: /mod/shodan/internetdb.md
---
# x shodan internetdb

在 shodan 的網絡資料庫中查找給定的 IP 信息

## Examples

先獲得當前主機對外 IP，再查找該 IP 的信息

```sh
x shodan idb
```

查找 關於 8.8.8.8 的信息

```sh
x shodan idb 8.8.8.8
```

## Usage

```sh
x shodan internetdb|idb <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 提供一個 IP。如果未提供 IP，則程序將自動使用 'x shodan ip' 獲取當前主機的對外 IP，並進行查詢。 |
