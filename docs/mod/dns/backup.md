---
url: /mod/dns/backup.md
---
# x dns backup

將當前 DNS 狀態保存到命名備份


::: tip 備份文件存放在 `$___X_CMD_ROOT_DATA/dns/backup/<name>.json`。
配合 `x dns restore` 使用，可在更換 DNS 前保存當前狀態。
:::


## Usage

```sh
x dns backup
```