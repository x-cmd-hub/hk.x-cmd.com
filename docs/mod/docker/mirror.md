---
url: /mod/docker/mirror.md
---
# x docker mirror

配置默認鏡像源，並從該鏡像源或者指定的鏡像源中拉取鏡像

## Examples

設置 "docker.m.daocloud.io" 為拉取鏡像的默認鏡像源

```sh
x docker mirror set "docker.m.daocloud.io"
```

從默認鏡像源中拉取鏡像

```sh
x docker mirror pull hello-world
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | 提供無需修改 Docker Daemon 即可從鏡像源下載鏡像的方法 |
| [x docker mirror set](#x-docker-mirror-set) | 設置拉取鏡像的默認鏡像源 |
| [x docker mirror unset](#x-docker-mirror-unset) | 取消設置鏡像源 |
| [x docker mirror get](#x-docker-mirror-get) | 查看當前設置的默認鏡像源 |


### x docker mirror pull

提供無需修改 Docker Daemon 即可從鏡像源下載鏡像的方法



::: info 原理：首先從鏡像網站下載鏡像，然後修改標籤（例如，下載 codeberg.org/x-cmd/alpine:latest，接着修改至 alpine:latest）。
如果需要修改 Docker 代理及鏡像源的, 可使用 `x docker daemon proxy` 或者 `x docker daemon mirror`
:::


- **Examples**:

從指定的 codeberg.org/x-cmd 拉取鏡像 kali-rolling:latest

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

設置 docker 鏡像源為 https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

設置 "docker.m.daocloud.io" 為拉取鏡像的默認鏡像, 該設置僅影響 `x docker mirror pull` 指令

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **Usage**:

```sh
x docker mirror pull [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | 鏡像源 |


### x docker mirror set

設置拉取鏡像的默認鏡像源


- **Usage**:

```sh
x docker mirror set
```

### x docker mirror unset

取消設置鏡像源


- **Usage**:

```sh
x docker mirror unset
```

### x docker mirror get

查看當前設置的默認鏡像源


- **Usage**:

```sh
x docker mirror get
```