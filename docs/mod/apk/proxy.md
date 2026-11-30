---
url: /mod/apk/proxy.md
---
# x apk proxy

顯示或更改 apk 當前使用的代理

## Examples

設置 apk 使用的代理

```sh
x apk proxy use http://127.0.0.1:8234
```

設置臨時的僅對當前 shell 有效的代理（優先級比 use 高）

```sh
x apk proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | 設置 apk 使用的代理 |
| [x apk proxy unuse](#x-apk-proxy-unuse) | 取消設置 apk 使用的代理 |
| [x apk proxy try](#x-apk-proxy-try) | 設置僅對當前 Shell 有效的代理 |
| [x apk proxy untry](#x-apk-proxy-untry) | 取消設置僅對當前 Shell 有效的代理 |
| [x apk proxy run](#x-apk-proxy-run) | 運行代理的代碼 |


### x apk proxy use

設置 apk 使用的代理


- **Usage**:

```sh
x apk proxy use
```

### x apk proxy unuse

取消設置 apk 使用的代理


- **Usage**:

```sh
x apk proxy unuse
```

### x apk proxy try

設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x apk proxy try
```

### x apk proxy untry

取消設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x apk proxy untry
```

### x apk proxy run

運行代理的代碼


- **Usage**:

```sh
x apk proxy run
```