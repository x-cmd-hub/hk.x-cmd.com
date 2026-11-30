---
url: /mod/docker/run.md
---
# x docker run

從鏡像創建並運行一個新容器

## Usage

```sh
x docker run [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--dind` | 往容器內掛載 /var/run/docker.sock, 從而容器可控制 docker daemon |
| `--pwd` | 當前目錄掛載到容器內的 /p 目錄 |
| `--home` | 當前用户的 home 目錄掛載到容器內的 /h 目錄 |
| `-x` | 在容器裏面安裝 x-cmd |
