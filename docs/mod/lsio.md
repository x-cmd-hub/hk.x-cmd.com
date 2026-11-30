---
url: /mod/lsio.md
---
# x lsio

LinuxServer.io 是一個專注於提供高質量 Docker 容器映像的社區項目。它提供的鏡像涵蓋了多種常見的服務器應用程序和工具，如 nginx,ffmpeg 等。

本模組是為讓用户能更好的使用 linuxserver.io 提供的鏡像而設計的。

## Examples

列出 linuxserver.io 團隊提供的所有 docker 鏡像

```sh
x lsio ls
```

獲取 linuxserver/code-server 鏡像的 README.md

```sh
x lsio readme code-server
```

生成配置 linuxserver/nginx 鏡像的 compose 模版文件

```sh
x lsio init nginx
```

根據 linuxserver/ffmpeg 鏡像的 README.md 文件內容開啓 AI 聊天

```sh
x lsio chat ffmpeg
```

在 linuxserver.io 網站中搜索指定內容

```sh
x lsio : ffmpeg
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lsio ls](/mod/lsio/ls.md) | 列出 linuxserver.io 提供的所有 docker 鏡像 |
| [x lsio readme](/mod/lsio/readme.md) | 獲取指定 linuxserver docker 鏡像的 README.md |
| [x lsio init](/mod/lsio/init.md) | 生成配置鏡像的 compose 模版文件 |
| [x lsio chat](/mod/lsio/chat.md) | 根據鏡像的 README.md 文件內容開啓 AI 聊天 |
| [x lsio ddgo](/mod/lsio/ddgo.md) | 在 linuxserver.io 網站中搜索指定內容 |
