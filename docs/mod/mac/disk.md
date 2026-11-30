---
url: /mod/mac/disk.md
---
# x mac disk

管理磁盤

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | 顯示磁盤列表 |
| [x mac disk info](#x-mac-disk-info) | 查看磁盤信息 |
| [x mac disk eject](#x-mac-disk-eject) | 彈出所有可以彈出的磁盤 |
| [x mac disk fs](#x-mac-disk-fs) | 列出 MacOS 系統支持的文件系統類型 |


### x mac disk list

顯示磁盤列表


- **Usage**:

```sh
x mac disk list|ls
```

### x mac disk info

查看磁盤信息


- **Usage**:

```sh
x mac disk info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 磁盤標識，如 /dev/disk0 |


### x mac disk eject

彈出所有可以彈出的磁盤


- **Usage**:

```sh
x mac disk eject
```

### x mac disk fs

列出 MacOS 系統支持的文件系統類型


- **Usage**:

```sh
x mac disk fs
```