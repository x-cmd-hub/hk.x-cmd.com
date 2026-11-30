---
url: /mod/apt/proxy.md
---
# x apt proxy

顯示或更改 apt 當前使用的代理

## Examples

設置 apt 使用的代理

```sh
x apt proxy use http://127.0.0.1:8234
```

設置臨時的僅對當前 shell 有效的代理（優先級比 use 高）

```sh
x apt proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | 設置 apt 使用的代理 |
| [x apt proxy unuse](#x-apt-proxy-unuse) | 取消設置 apt 使用的代理 |
| [x apt proxy try](#x-apt-proxy-try) | 設置僅對當前 Shell 有效的代理 |
| [x apt proxy untry](#x-apt-proxy-untry) | 取消設置僅對當前 Shell 有效的代理 |
| [x apt proxy run](#x-apt-proxy-run) | 運行代理的代碼 |


### x apt proxy use

設置 apt 使用的代理


- **Usage**:

```sh
x apt proxy use
```

### x apt proxy unuse

取消設置 apt 使用的代理


- **Usage**:

```sh
x apt proxy unuse
```

### x apt proxy try

設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x apt proxy try
```

### x apt proxy untry

取消設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x apt proxy untry
```

### x apt proxy run

運行代理的代碼


- **Usage**:

```sh
x apt proxy run
```