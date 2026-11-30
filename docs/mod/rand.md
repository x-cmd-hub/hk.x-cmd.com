---
url: /mod/rand.md
---
# x rand

生成隨機數據，包括 UUID、整數、浮點數、字符串、郵箱地址、IP 地址等

## Examples

示例: 生成 0-32767 之間的隨機整數

```sh
x rand
```

示例: 生成 0-32767 之間的隨機整數

```sh
x rand int
```

示例: 生成 1-100 之間的隨機整數

```sh
x rand int 1 100
```

示例: 生成 0-100 之間帶 4 位小數的浮點數

```sh
x rand float 0 100 4
```

示例: 生成 6 位隨機數字

```sh
x rand digit 6
```

示例: 生成 UUID

```sh
x rand uuid
```

示例: 生成 UUIDv7 格式唯一標識符

```sh
x rand uuidv7
```

示例: 生成 16 位隨機字符串

```sh
x rand string 16
```

示例: 生成 5 個 8 位隨機字符串

```sh
x rand string 8 5
```

示例: 生成 10 位隨機字母字符串

```sh
x rand alpha 10
```

示例: 生成 12 位隨機字母數字字符串

```sh
x rand alphanum 12
```

示例: 生成 8 位隨機小寫字母

```sh
x rand lower 8
```

示例: 生成 8 位隨機大寫字母

```sh
x rand upper 8
```

示例: 生成隨機郵箱地址

```sh
x rand email
```

示例: 生成 5 個隨機郵箱地址

```sh
x rand email 5
```

示例: 生成隨機 IP 地址

```sh
x rand ip
```

示例: 生成 10 個隨機 IP 地址

```sh
x rand ip 10
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x rand uuid](/mod/rand/uuid.md) | 生成 UUID（通用唯一標識符） |
| [x rand uuidv7](/mod/rand/uuidv7.md) | 生成 UUIDv7 格式的唯一標識符 |
| [x rand int](/mod/rand/int.md) | 生成指定範圍的隨機整數 |
| [x rand float](/mod/rand/float.md) | 生成指定範圍的隨機浮點數 |
| [x rand decimal](/mod/rand/decimal.md) | 生成 0-1 之間的隨機小數 |
| [x rand digit](/mod/rand/digit.md) | 生成指定長度的隨機數字字符串 |
| [x rand string](/mod/rand/string.md) | 生成隨機字符串（包含字母、數字和特殊字符） |
| [x rand alpha](/mod/rand/alpha.md) | 生成隨機字母字符串 |
| [x rand alphanum](/mod/rand/alphanum.md) | 生成隨機字母數字字符串 |
| [x rand lower](/mod/rand/lower.md) | 生成隨機小寫字母字符串 |
| [x rand upper](/mod/rand/upper.md) | 生成隨機大寫字母字符串 |
| [x rand email](/mod/rand/email.md) | 生成隨機郵箱地址 |
| [x rand ip](/mod/rand/ip.md) | 生成隨機 IPv4 地址 |
