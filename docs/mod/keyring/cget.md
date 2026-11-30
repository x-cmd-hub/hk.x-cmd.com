---
url: /mod/keyring/cget.md
---
# x keyring cget

iCloud Keychain 取(macOS-only;`c` = cloud)—— 不走 login keychain,跨 Apple 設備同步

## Usage

```sh
x keyring cget [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service 名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-keyring,跨 Apple 設備共享) |
