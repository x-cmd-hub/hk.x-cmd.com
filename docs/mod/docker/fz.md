---
url: /mod/docker/fz.md
---
# x docker fz

基於 fzf 的交互式 Docker 管理界面，支持容器與鏡像的快速選擇與操作


::: tip
- ctrl-w：切換預覽窗口是否換行
- ctrl-r：切換預覽窗口大小或隱藏
- ctrl-s/tab：切換視圖（鏡像/容器）
- enter：打開操作菜單
:::


## Examples

打開交互式界面，瀏覽並操作正在運行的容器

```sh
x docker fz
```

打開交互式界面，查看本地鏡像並執行刪除、運行等操作

```sh
x docker fz img
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | 交互式瀏覽和選擇本地 Docker 鏡像，可用於後續操作如運行或刪除 |
| [x docker fz ps](#x-docker-fz-ps) | 交互式列出正在運行的容器，可執行常見操作如進入、停止、查看詳情等 |


### x docker fz img

交互式瀏覽和選擇本地 Docker 鏡像，可用於後續操作如運行或刪除


- **Usage**:

```sh
x docker fz img
```

### x docker fz ps

交互式列出正在運行的容器，可執行常見操作如進入、停止、查看詳情等


- **Usage**:

```sh
x docker fz ps
```