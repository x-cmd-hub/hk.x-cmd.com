---
url: /mod/shodan/entitydb.md
---
# x shodan entitydb

查詢美國上市企業的信息

## Examples

列出美國上市企業

```sh
x shodan entitydb ls
```

網絡資料庫中搜索 谷歌公司的信息

```sh
x shodan entitydb search GOOGL
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | 列出美國上市企業 |
| [x shodan entitydb search](#x-shodan-entitydb-search) | 搜索美國上市企業 |


### x shodan entitydb ls

列出美國上市企業


- **Usage**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

搜索美國上市企業


- **Usage**:

```sh
x shodan entitydb search <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 提供一個企業的名字 或者 一個ID |
