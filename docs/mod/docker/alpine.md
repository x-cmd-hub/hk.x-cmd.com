---
url: /mod/docker/alpine.md
---
# x docker alpine

基於 alpine 鏡像的軟件沙盒


::: info 主要目標：
- 快速運行應用: 快速運行 alpine apk 包管理器中的近 3 萬個應用，以及 go, rust, node/deno/bun, pip 等生態中的大量應用。首次運行時，會按需構建本地鏡像，後續運行將直接使用緩存，提高效率。
- 應用沙盒: 提供一個隔離的運行環境，確保應用運行的安全性，避免對主機系統造成影響。



未來計劃:
- 適配 podman 等容器運行時。
- 以合適的方式集成 x-cmd, pixi, adsf, pkgx 等工具，擴展功能。
:::

::: tip
該功能處於實驗測試階段，可能不穩定，未來版本中可能會發生重大變更。
:::


## Examples

運行 typeinc，測試你的打字速度和準確率

```sh
xd alp typeinc
```

使用 Google 官方的 gemini-cli 工具，體驗 Gemini 模型的命令列交互

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

查詢 bing.com 的 ASN 和 IP 路由信息

```sh
xd alp asn -n bing.com
```

分析多個域名的註冊狀態和可用性

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

運行 firework，在終端中欣賞美麗的煙花（在容器中使用 cargo 從 firework-rs 項目獲取源碼並編譯）

```sh
xd alp cargo/firework-rs:firework
```

將 ASCII 字符信息以 YAML 格式傳入 yq 進行處理

```sh
x ascii --yml | xd alp yq
```

## Usage

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 軟件的可用命令 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | 管理由 "x docker alpine" 創建的鏡像（以 xal- 為前綴的鏡像） |
| [x docker alpine ps](#x-docker-alpine-ps) | 查看由 "x docker alpine" 創建的容器（以 xal- 為前綴的容器） |
| [x docker alpine fz](#x-docker-alpine-fz) | 基於 fzf 的交互式 Docker 管理界面，支持容器與鏡像的快速選擇與操作 |
| [x docker alpine snap](#x-docker-alpine-snap) | 運行指定的軟件包，如果本地沒有該鏡像，會自動構建 |


### x docker alpine image

管理由 "x docker alpine" 創建的鏡像（以 xal- 為前綴的鏡像）


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | 列出鏡像 |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | 判斷指定的鏡像是否存在 |
| [x docker alpine image id](#x-docker-alpine-image-id) | 獲取指定鏡像的鏡像 ID |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | 列出本地所有鏡像的鏡像 ID |


### x docker alpine image ls

列出鏡像


- **Usage**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

判斷指定的鏡像是否存在


- **Examples**:

判斷是否存在名為 alpine 且標籤為 latest 的鏡像

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像名稱（如 alpine:latest）。若未指定標籤，默認為 latest。 |


### x docker alpine image id

獲取指定鏡像的鏡像 ID


- **Examples**:

獲取鏡像 alpine:latest 的 ID

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker alpine|alp image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像名稱（如 alpine:latest）。若未指定標籤，默認為 latest。 |


### x docker alpine image lsid

列出本地所有鏡像的鏡像 ID


- **Usage**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

查看由 "x docker alpine" 創建的容器（以 xal- 為前綴的容器）


- **Usage**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

基於 fzf 的交互式 Docker 管理界面，支持容器與鏡像的快速選擇與操作



::: tip
- ctrl-w：切換預覽窗口是否換行
- ctrl-r：切換預覽窗口大小或隱藏
- ctrl-s/tab：切換視圖（鏡像/容器）
- enter：打開操作菜單
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker alpine fz img](#x-docker-alpine-fz-img) | 交互式瀏覽和選擇本地 Docker 鏡像，可用於後續操作如運行或刪除 |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | 交互式列出正在運行的容器，可執行常見操作如進入、停止、查看詳情等 |


### x docker alpine fz img

交互式瀏覽和選擇本地 Docker 鏡像，可用於後續操作如運行或刪除


- **Usage**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

交互式列出正在運行的容器，可執行常見操作如進入、停止、查看詳情等


- **Usage**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

運行指定的軟件包，如果本地沒有該鏡像，會自動構建


- **Usage**:

```sh
x docker alpine|alp snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件的可用命令 |
