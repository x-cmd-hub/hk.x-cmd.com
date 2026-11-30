---
url: /mod/keyring/cls.md
---
# x keyring cls

iCloud Keychain 列(macOS-only)


::: tip
解析 `security dump-keychain` 輸出(默認搜索列表包含 iCloud),跟 `ls` 一樣過濾。當前 namespace 默認;`-a` 列全部。
:::


## Usage

```sh
x keyring cls [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 可選 service 過濾 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-keyring,跨 Apple 設備共享) |
| `-a`, `--all` | 列所有 namespace |
