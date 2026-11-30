---
url: /mod/pacman/proxy.md
---
# x pacman proxy

顯示或更改 pacman 當前使用的代理

## Examples

設置 pacman 使用的代理

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

設置臨時的僅對當前 shell 有效的代理（優先級比 use 高）

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | 設置 pacman 使用的代理 |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | 取消設置 pacman 使用的代理 |
| [x pacman proxy try](#x-pacman-proxy-try) | 設置僅對當前 Shell 有效的代理 |
| [x pacman proxy untry](#x-pacman-proxy-untry) | 取消設置僅對當前 Shell 有效的代理 |
| [x pacman proxy run](#x-pacman-proxy-run) | 運行代理的代碼 |


### x pacman proxy use

設置 pacman 使用的代理


- **Usage**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

取消設置 pacman 使用的代理


- **Usage**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

取消設置僅對當前 Shell 有效的代理


- **Usage**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

運行代理的代碼


- **Usage**:

```sh
x pacman proxy|--xproxy run
```