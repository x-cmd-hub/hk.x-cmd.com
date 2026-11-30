---
url: /mod/dnf/proxy.md
---
# x dnf proxy

顯示或更改 dnf 當前使用的代理

## Examples

設置 dnf 使用的代理

```sh
x dnf proxy use http://127.0.0.1:8234
```

設置臨時的僅對當前 shell 有效的代理（優先級比 use 高）

```sh
x dnf proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | 設置 dnf 使用的代理 |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | 取消設置 dnf 使用的代理 |
| [x dnf proxy try](#x-dnf-proxy-try) | 設置僅對當前 Shell 有效的代理 |
| [x dnf proxy untry](#x-dnf-proxy-untry) | 取消設置僅對當前 Shell 有效的代理 |
| [x dnf proxy run](#x-dnf-proxy-run) | 運行代理的代碼 |


### x dnf proxy use

設置 dnf 使用的代理


- **Usage**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

取消設置 dnf 使用的代理


- **Usage**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x dnf proxy try
```

### x dnf proxy untry

取消設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x dnf proxy untry
```

### x dnf proxy run

運行代理的代碼


- **Usage**:

```sh
x dnf proxy run
```