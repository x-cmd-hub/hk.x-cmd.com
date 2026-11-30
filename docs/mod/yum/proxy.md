---
url: /mod/yum/proxy.md
---
# x yum proxy

顯示或更改 yum 當前使用的代理

## Examples

設置 yum 使用的代理

```sh
x yum proxy use http://127.0.0.1:8234
```

設置臨時的僅對當前 shell 有效的代理（優先級比 use 高）

```sh
x yum proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | 設置 yum 使用的代理 |
| [x yum proxy unuse](#x-yum-proxy-unuse) | 取消設置 yum 使用的代理 |
| [x yum proxy try](#x-yum-proxy-try) | 設置僅對當前 Shell 有效的代理 |
| [x yum proxy untry](#x-yum-proxy-untry) | 取消設置僅對當前 Shell 有效的代理 |
| [x yum proxy run](#x-yum-proxy-run) | 運行代理的代碼 |


### x yum proxy use

設置 yum 使用的代理


- **Usage**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

取消設置 yum 使用的代理


- **Usage**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

取消設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

運行代理的代碼


- **Usage**:

```sh
x yum proxy|--xproxy run
```