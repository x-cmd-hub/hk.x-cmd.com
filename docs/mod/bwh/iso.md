---
url: /mod/bwh/iso.md
---
# x bwh iso

管理 VPS 的 ISO 鏡像。

## Examples

查看已安裝的鏡像信息及提供安裝的鏡像信息。

```sh
x bwh iso
```

查看當前安裝的鏡像信息

```sh
x bwh iso current
```

設置要從中啓動的 ISO 鏡像為 ubuntu-20.04-x86_64

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | 查看當前的鏡像信息 |
| [x bwh iso ls](#x-bwh-iso-ls) | 查看可用操作系統陣列 |
| [x bwh iso unmount](#x-bwh-iso-unmount) | 刪除 ISO 鏡像，並配置 VM 從主存儲中啓動。 |
| [x bwh iso mount](#x-bwh-iso-mount) | 設置要從中啓動的 ISO 鏡像。 |


### x bwh iso current

查看當前的鏡像信息


- **Usage**:

```sh
x bwh iso current
```

### x bwh iso ls

查看可用操作系統陣列


- **Usage**:

```sh
x bwh iso ls
```

### x bwh iso unmount

刪除 ISO 鏡像，並配置 VM 從主存儲中啓動。


- **Usage**:

```sh
x bwh iso unmount
```

### x bwh iso mount

設置要從中啓動的 ISO 鏡像。


- **Usage**:

```sh
x bwh iso mount
```