---
url: /mod/keyring/get.md
---
# x keyring get

從 keychain 取已落盤的密碼

## Examples

namespace 默認 x-cmd-&lt;UID&gt;;用 --ns 看其他 namespace 的條目

```sh
x keyring get --ns alice github
```

## Usage

```sh
x keyring get [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service 名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-&lt;UID&gt;) |
