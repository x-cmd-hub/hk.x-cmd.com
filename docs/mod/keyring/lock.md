---
url: /mod/keyring/lock.md
---
# x keyring lock

備用,macOS 真鎖;其它 OS no-op + 提示

## Examples

macOS 真鎖;Linux / Windows 是 daemon-managed,no-op + 提示

```sh
x keyring lock
```

Windows 鎖屏(macOS / Linux 用 OS 自己的:Cmd-Ctrl-Q / Super-L)

```sh
x keyring lock --screen
```

## Usage

```sh
x keyring lock
```