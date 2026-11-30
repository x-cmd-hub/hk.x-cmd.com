---
url: /mod/keyring/get_.md
---
# x keyring get_

get 的腳本變體 — 寫到變量,適合在腳本里 round-trip 不丟尾字節


::: tip
與 `get` 的差異:密碼放進 shell 變量,不直接打印 —— 腳本里沒有 `$()` 加尾 \n 的副作用,適合需要原樣存回 / 二次處理的場景。
:::


## Examples

把密碼放進當前 shell 的 $x_,腳本可接着處理

```sh
x keyring get_ github
```

## Usage

```sh
x keyring get_ [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service 名 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(默認 x-cmd-&lt;UID&gt;) |
