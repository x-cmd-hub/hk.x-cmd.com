---
url: /mod/scoop/proxy.md
---
# x scoop proxy

通過 x-cmd proxy 模組使用代理

## Examples

設置 Scoop 使用的代理

```sh
x scoop proxy use http://127.0.0.1:8234
```

設置臨時的僅對當前 shell 有效的代理（優先級比 use 高）

```sh
x scoop proxy try http://127.0.0.1:8234
```

## Usage

```sh
x scoop proxy
```