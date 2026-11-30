---
url: /mod/keyring/ls.md
---
# x keyring ls

列條目(默認只看當前 UID 自己的);輸出 service&lt;TAB&gt;namespace


::: tip
backend 決定枚舉能力:keychain 走 `security dump-keychain` awk 解析 (真實列出所有 genp);KWallet 走 `kwalletcli5 -l`;SecretService 沒全局 list,只能 `secret-tool search service <svc>`。Linux 下 `-a`(列所有 namespace)經常空,正常。
:::


## Examples

列當前 UID 自己的條目

```sh
x keyring ls
```

只列 service=github 的條目

```sh
x keyring ls github
```

看指定 namespace 下的條目

```sh
x keyring ls --ns alice
```

列所有 namespace(繞過 UID 隔離)

```sh
x keyring ls -a
```

## Usage

```sh
x keyring ls [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 可選 service 過濾 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | 列所有 namespace(繞過 UID 隔離) |
