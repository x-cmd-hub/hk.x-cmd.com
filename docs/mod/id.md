---
url: /mod/id.md
---
# x id

增強版 `id` 命令，提供彩色結構化輸出。

以可讀格式顯示用户 ID、組 ID 和所屬組。

輸出結構化，既易於顯示，也便於 grep 過濾。



自動檢測 TTY，管道輸出時禁用顏色。

未知選項自動回退到原生 `id` 命令。


::: tip 輸出字段説明：
- uid: 用户 ID 和用户名
- gid: 主組 ID 和組名
- groups: 所有附屬組
:::


## Examples

顯示當前用户的 UID、GID 和所屬組（彩色輸出）

```sh
x id
```

顯示指定用户的身份信息

```sh
x id root
```

執行原生 id 命令並傳遞參數

```sh
x id --exec -u
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x id cat](/mod/id/cat.md) | 格式化顯示用户身份（默認） |
| [x id uid](/mod/id/uid.md) | 僅顯示數字 UID |
| [x id uid_](/mod/id/uid_.md) | 將 UID 結果存入 x_ 變量 |
| [x id gid](/mod/id/gid.md) | 僅顯示數字 GID |
| [x id gid_](/mod/id/gid_.md) | 將 GID 結果存入 x_ 變量 |
