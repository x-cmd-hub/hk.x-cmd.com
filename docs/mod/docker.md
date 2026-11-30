---
url: /mod/docker.md
---
# x docker

基於 x-cmd 封裝原生 Docker 命令，提供更友好的交互式操作界面與快捷命令，簡化容器與鏡像管理流程，提升日常開發與運維效率。


::: tip
交互式環境默認設置了一個別名 `alias xd='x docker'`
:::


## Examples

從 ECR 拉取 ubuntu 鏡像

```sh
x docker ecpull ubuntu
```

啓動一個新的容器並安裝 x-cmd，但不會更改 rc 文件，默認不啓動 x-cmd，需要手動執行 `x-cmd`

```sh
x docker run -x [OPTIONS] <IMAGE>
```

在正在運行的容器中安裝 x-cmd，並執行命令，會嘗試更改rc文件

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

基於 fzf 的交互式 Docker 管理界面，支持容器與鏡像的快速選擇與操作

```sh
xd fz
```

從 ECR 拉取 alpine 鏡像

```sh
x docker ecpull alpine
```

運行 typeinc，測試你的打字速度和準確率

```sh
xd alp typeinc
```

查詢 bing.com 的 ASN 和 IP 路由信息

```sh
xd alp asn -n bing.com
```

將 ascii 輸出以 YAML 流形式傳給容器中的 yq 處理

```sh
x ascii --yml | xd alp yq
```

## Usage

```sh
x docker [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `docker` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker lz](/mod/docker/lz.md) | 通過 lazydocker 圖形界面管理 Docker 容器、鏡像、網絡等資源 |
| [x docker fz](/mod/docker/fz.md) | 基於 fzf 的交互式 Docker 管理界面，支持容器與鏡像的快速選擇與操作 |
| [x docker alpine](/mod/docker/alpine.md) | 基於 alpine 鏡像的軟件沙盒 |
| [x docker ubuntu](/mod/docker/ubuntu.md) | 基於 ubuntu 鏡像的軟件沙盒 |
| [x docker kali](/mod/docker/kali.md) | 基於 kali 鏡像的軟件沙盒 |
| [x docker debian](/mod/docker/debian.md) | 基於 debian 鏡像的軟件沙盒 |
| [x docker fedora](/mod/docker/fedora.md) | 基於 fedora 鏡像的軟件沙盒 |
| [x docker daemon](/mod/docker/daemon.md) | 管理 Docker 守護進程，可配置代理、鏡像源以及重啓。 |
| [x docker mirror](/mod/docker/mirror.md) | 配置默認鏡像源，並從該鏡像源或者指定的鏡像源中拉取鏡像 |
| [x docker setup](/mod/docker/setup.md) | 向 docker 容器中注入 x-cmd |
| [x docker refit](/mod/docker/refit.md) | 重構指定的 Docker 鏡像 |
| [x docker snap](/mod/docker/snap.md) | 運行指定的軟件包，如果本地沒有該鏡像，會自動構建 |
| [x docker snapx](/mod/docker/snapx.md) | 以交互方式進入指定的容器，並執行命令 |
| [x docker image](/mod/docker/image.md) | 管理鏡像 |
| [x docker images](/mod/docker/images.md) | 列出鏡像 |
| [x docker ecpull](/mod/docker/ecpull.md) | 通過 Amazon ECR 拉取 Docker 基礎鏡像 |
| [x docker container](/mod/docker/container.md) | 管理容器 |
| [x docker ps](/mod/docker/ps.md) | 列出容器 |
| [x docker run](/mod/docker/run.md) | 從鏡像創建並運行一個新容器 |
| [x docker exec](/mod/docker/exec.md) | 在運行中的容器中執行命令 |
| [x docker network](/mod/docker/network.md) | 管理網絡 |
| [x docker info](/mod/docker/info.md) | 顯示系統範圍的信息 |
| [x docker init](/mod/docker/init.md) | 使用交互模式初始化 docker 模組配置 |
| [x docker cfg](/mod/docker/cfg.md) | 管理與 docker 模組相關的配置文件和偏好設置 |
| [x docker cur](/mod/docker/cur.md) | 管理 docker 模組的當前會話默認值 |
