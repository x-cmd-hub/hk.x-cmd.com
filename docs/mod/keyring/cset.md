---
url: /mod/keyring/cset.md
---
# x keyring cset

iCloud Keychain 寫(macOS-only)—— 同步到 Apple 設備


::: tip
需要 iCloud Keychain 系統設置打開。Linux / Windows 上 `x keyring cset` 直接 exit 64。
:::


## Usage

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service 名 |
| `#2` | password(留空從 stdin / tty 提示) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-keyring,跨 Apple 設備共享) |
