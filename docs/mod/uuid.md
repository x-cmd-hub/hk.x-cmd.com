---
url: /mod/uuid.md
---
# x uuid

生成 UUID（通用唯一標識符），支持 UUIDv4 和 UUIDv7 格式。 UUIDv7 是時間有序的（RFC 9562, 2024），天然可排序，資料庫索引性能優於 UUIDv4。


::: tip
本模組從 `x rand uuid` 獨立而來（v0.8.13 起），`x rand uuid` 現已指向 `x uuid`
:::

::: tip
需要更強的隨機性和隱藏生成時間時用 v4（即 `x uuid get`）；在日誌、排序等有序場景中，v7 是更好的選擇
:::


## Examples

示例: 生成一個 UUID

```sh
x uuid
```

示例: 生成一個 UUID（優先使用系統命令，回退到 pv4）

```sh
x uuid get
```

示例: 生成一個 UUIDv7（優先利用系統 UUID 隨機位 + 當前時間戳）

```sh
x uuid v7
```

示例: 生成一個 UUIDv4（優先系統命令，回退 urandom）

```sh
x uuid v4
```

示例: 從 UUIDv7 反算毫秒級時間戳

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x uuid get](/mod/uuid/get.md) | 生成 UUID（優先使用系統 uuid/uuidgen 命令，不可用時回退到 pv4） |
| [x uuid v4](/mod/uuid/v4.md) | 生成 UUIDv4（優先使用系統命令，不可用時回退到純 urandom 生成） |
| [x uuid pv4](/mod/uuid/pv4.md) | 純 UUIDv4 生成（使用 /dev/urandom，不依賴系統 uuid/uuidgen 命令） |
| [x uuid v7](/mod/uuid/v7.md) | 生成 UUIDv7（RFC 9562 時間有序格式）。

優先利用系統 UUID 隨機源（/proc/sys/kernel/random/uuid 或 uuid/uuidgen 命令）的隨機位，搭配當前 v7 時間戳；

若系統無可用的 UUID 隨機源，則回退到純 UUIDv7（pv7）生成。 |
| [x uuid pv7](/mod/uuid/pv7.md) | 純 UUIDv7 生成（使用 /dev/urandom，不依賴系統 uuid/uuidgen 命令） |
| [x uuid parsev7](/mod/uuid/parsev7.md) | 從 UUIDv7 字符串中提取編碼的毫秒級 Unix 時間戳 |
