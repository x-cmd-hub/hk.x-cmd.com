---
url: /mod/keyring/unlock.md
---
# x keyring unlock

備用,macOS 真解鎖;其它 OS no-op + 提示(daemon-managed)


::: tip
macOS-only:其它 OS 由 daemon / login session 管理,無 CLI unlock。Linux secret_service / kwallet 自動在 user login 時 unlock;Windows CM 在 user logon 時 unlock。要強制重新解鎖,登出再登入。
:::


## Examples

macOS 提示輸密碼;其它 OS no-op + 提示

```sh
x keyring unlock
```

macOS 腳本里 pipe 一次密碼解鎖

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## Usage

```sh
x keyring unlock
```