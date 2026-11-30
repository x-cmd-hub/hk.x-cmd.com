---
url: /mod/docker/image.md
---
# x docker image

管理鏡像

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | 列出鏡像 |
| [x docker image exist](#x-docker-image-exist) | 判斷指定的鏡像是否存在 |
| [x docker image id](#x-docker-image-id) | 獲取指定鏡像的鏡像 ID |
| [x docker image lsid](#x-docker-image-lsid) | 列出本地所有鏡像的鏡像 ID |


### x docker image ls

列出鏡像


- **Usage**:

```sh
x docker image|img ls
```

### x docker image exist

判斷指定的鏡像是否存在


- **Examples**:

判斷是否存在名為 alpine 且標籤為 latest 的鏡像

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像名稱（如 alpine:latest）。若未指定標籤，默認為 latest。 |


### x docker image id

獲取指定鏡像的鏡像 ID


- **Examples**:

獲取鏡像 alpine:latest 的 ID

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像名稱（如 alpine:latest）。若未指定標籤，默認為 latest。 |


### x docker image lsid

列出本地所有鏡像的鏡像 ID


- **Usage**:

```sh
x docker image|img lsid
```