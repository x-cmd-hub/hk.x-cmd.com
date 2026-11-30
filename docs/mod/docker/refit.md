---
url: /mod/docker/refit.md
---
# x docker refit

重構指定的 Docker 鏡像

## Examples

基於 alpine 鏡像, 在本地創建名為 alpine-with-jq 的鏡像, 該鏡像構建時執行 'apk add jq' 命令

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

基於 alpine 鏡像, 在本地創建名為 alpine-with-jq 的鏡像, 該鏡像構建時執行 prepare.sh 腳本.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

基於 Ubuntu 鏡像, 在本地創建名為 ubuntu-with-nodejs 的鏡像, 該鏡像構建時執行 'apt install -y nodejs' 命令

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## Usage

```sh
x docker refit
```