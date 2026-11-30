---
url: /mod/proxy.md
---
# x proxy

用於設置代理的工具

## Examples

將所有代理相關的環境變量設置為 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

解除當前 shell 環境中的所有代理設置

```sh
x proxy unset
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x proxy set](/mod/proxy/set.md) | 設置當前 shell 環境中的代理設置，若沒有參數，則顯示當前的設置(如 http_proxy, https_proxy) |
| [x proxy unset](/mod/proxy/unset.md) | 解除當前 shell 環境中的所有代理設置 |
| [x proxy ls](/mod/proxy/ls.md) | 顯示所有代理相關的環境變量 |
