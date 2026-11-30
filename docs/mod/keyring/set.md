---
url: /mod/keyring/set.md
---
# x keyring set

把密碼寫到 keychain:namespace 默認 x-cmd-&lt;UID&gt;。管道喂密碼(或 tty 靜默提示)


::: tip
位置參數順序:service 在前,可選 password 在後。namespace 不再是位置參數 —— 走 `--ns`。
:::


## Examples

tty 上靜默提示輸密碼

```sh
x keyring set github alice
```

腳本里 pipe stdin(推薦 printf,不要 echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

覆蓋默認 namespace,讓 deploy 腳本獨立於 x-cmd-&lt;UID&gt;

```sh
x keyring set --ns deploy-bot github alice
```

## Usage

```sh
x keyring set [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service 名 |
| `#2` | password(留空從 stdin / tty 提示) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-&lt;UID&gt;) |
