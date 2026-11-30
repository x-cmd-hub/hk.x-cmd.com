---
url: /mod/keyring/cget_.md
---
# x keyring cget_

cget 的腳本變體 — iCloud Keychain 取到變量,適合腳本 round-trip


::: tip
與 `cget` 的差異:密碼放進 shell 變量,不直接打印 —— 腳本里沒有 `$()` 加尾 \n 的副作用。
:::


## Usage

```sh
x keyring cget_ [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service 名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-keyring,跨 Apple 設備共享) |
