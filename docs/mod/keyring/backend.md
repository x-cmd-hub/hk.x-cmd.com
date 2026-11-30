---
url: /mod/keyring/backend.md
---
# x keyring backend

切換 / 查詢 OS 後端(keychain / secret_service / kwallet / windows / null)


::: tip
優先級:env &gt; marker 文件 &gt; OS 自動識別(Darwin = keychain, Linux = secret_service, Windows = 本地 Credential Manager)。
:::

::: tip
`windows` 後端:Windows 上用 Credential Manager 存儲(`x keyring backend set windows`);首次調用帶 ~1s 冷啓動,適合少調場景。
:::

::: tip
`null` = 禁用 keyring,適合 CI / sandbox。
:::


## Examples

列出所有可用後端

```sh
x keyring backend ls
```

打印當前生效的後端

```sh
x keyring backend get
```

pin 到 secret_service

```sh
x keyring backend set secret_service
```

pin 到 Windows Credential Manager

```sh
x keyring backend set windows
```

禁用 keyring(拒所有調用)

```sh
x keyring backend set null
```

## Usage

```sh
x keyring backend
```