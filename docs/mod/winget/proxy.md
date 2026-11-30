---
url: /mod/winget/proxy.md
---
# x winget proxy

顯示或更改 winget 當前使用的代理

## Examples

設置 winget 使用的代理

```sh
x winget proxy use http://127.0.0.1:8234
```

設置臨時的僅對當前 shell 有效的代理（優先級比 use 高）

```sh
x winget proxy try http://127.0.0.1:8234
```

## Usage

```sh
x winget proxy
```