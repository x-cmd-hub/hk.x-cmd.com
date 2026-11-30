---
url: /mod/docker/daemon.md
---
# x docker daemon

管理 Docker 守護進程，可配置代理、鏡像源以及重啓。


::: info
該命令修改 /etc/docker/daemon.json 文件來配置 docker daemo，因此使用了 sudo 模組來運行命令。
:::


## Examples

設置 docker 鏡像源為 "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

查看設置的鏡像源

```sh
x docker daemon mirror info
```

設置 daemon 代理為 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

取消設置 daemon 代理

```sh
x docker daemon proxy unset
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | 修改 /etc/docker/daemon.json 文件配置註冊表源，需重啓生效。 |
| [x docker daemon proxy](#x-docker-daemon-proxy) | 管理 docker daemon 代理配置 |
| [x docker daemon restart](#x-docker-daemon-restart) | 重新啓動 docker 和 daemon. 這是一個高風險操作, 處於運行或暫停狀態的容器會被停止. |


### x docker daemon mirror

修改 /etc/docker/daemon.json 文件配置註冊表源，需重啓生效。


- **Examples**:

設置 docker 鏡像源為 "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

取消設置鏡像源

```sh
x docker daemon mirror unset
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | 設置鏡像源 |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | 取消設置鏡像源 |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | 查看設置的鏡像源 |


### x docker daemon mirror set

設置鏡像源


- **Examples**:

設置 docker 鏡像源為 "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **Usage**:

```sh
x docker daemon|d mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源地址 |


### x docker daemon mirror unset

取消設置鏡像源


- **Usage**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

查看設置的鏡像源


- **Usage**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

管理 docker daemon 代理配置


- **Examples**:

設置 daemon 代理為 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

取消設置 daemon 代理

```sh
x docker daemon proxy unset
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | 設置 daemon 代理 |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | 取消 daemon 進程代理 |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | 查看 daemon 代理配置 |


### x docker daemon proxy set

設置 daemon 代理


- **Examples**:

設置 daemon 代理為 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **Usage**:

```sh
x docker daemon|d proxy set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 代理地址 |


### x docker daemon proxy unset

取消 daemon 進程代理


- **Usage**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

查看 daemon 代理配置


- **Usage**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

重新啓動 docker 和 daemon. 這是一個高風險操作, 處於運行或暫停狀態的容器會被停止.


- **Usage**:

```sh
x docker daemon|d restart
```