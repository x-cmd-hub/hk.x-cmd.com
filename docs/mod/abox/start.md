---
url: /mod/abox/start.md
---
# x abox start

啓動一個新的 abox 容器


::: tip 如果不指定容器名稱，默認使用 "abox-0"。
使用 --pass 或 --key 時必須指定 --port。
:::


## Examples

使用 SSH 公鑰啓動容器並映射端口

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

刪除默認容器

```sh
x abox rm
```

啓動默認容器（無 SSH）

```sh
x abox start
```

使用隨機密碼啓動容器，然後通過 SSH 連接（密碼見啓動輸出）

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

使用 SSH 公鑰啓動名為 mybox 的容器，然後使用對應私鑰連接

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

啓動容器並共享宿主機 Docker（容器內可直接使用 docker 命令）

```sh
x abox start --dind
```

## Usage

```sh
x abox start [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--key` |  | SSH 公鑰文件路徑（需要 --port） |
| `--pass` |  | SSH 密碼（需要 --port，使用 "-" 自動生成隨機密碼） |
| `--port`, `-p` |  | SSH 端口映射（主機端口） |
| `--name`, `-n` |  | 容器名稱 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--dind` | 掛載宿主機的 Docker socket，使容器內可使用宿主機的 Docker（與 x docker run --dind 一致） |
