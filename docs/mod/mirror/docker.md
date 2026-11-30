---
url: /mod/mirror/docker.md
---
# x mirror docker

設置 docker 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror docker pull](#x-mirror-docker-pull) | 提供無需修改 Docker Daemon 即可從鏡像源下載鏡像的方法 |
| [x mirror docker set](#x-mirror-docker-set) | 設置拉取鏡像的默認鏡像源 |
| [x mirror docker unset](#x-mirror-docker-unset) | 取消設置鏡像源 |
| [x mirror docker get](#x-mirror-docker-get) | 查看當前設置的默認鏡像源 |


### x mirror docker pull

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
x mirror docker pull [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | 鏡像源 |


### x mirror docker set

設置拉取鏡像的默認鏡像源


- **Usage**:

```sh
x mirror docker set
```

### x mirror docker unset

取消設置鏡像源


- **Usage**:

```sh
x mirror docker unset
```

### x mirror docker get

查看當前設置的默認鏡像源


- **Usage**:

```sh
x mirror docker get
```