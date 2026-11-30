---
url: /mod/bwh/snapshot.md
---
# x bwh snapshot

管理 VPS 的快照。

## Examples

列出當前 VPS 的所有可用快照。

```sh
x bwh snapshot list
```

創建一個帶有給定描述的新快照。

```sh
x bwh snapshot create <description>
```

刪除指定的快照。

```sh
x bwh snapshot delete <fileName>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | 創建快照。 |
| [x bwh snapshot list](#x-bwh-snapshot-list) | 獲取快照列表。 |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | 通過文件名刪除快照。 |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | 通過文件名還原快照。 |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | 設置或刪除粘性屬性。 |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | 禁用設置或刪除粘性屬性的功能。 |
| [x bwh snapshot export](#x-bwh-snapshot-export) | 生成一個令牌，可以將快照轉移到另一個實例。 |
| [x bwh snapshot import](#x-bwh-snapshot-import) | 從 VEID 和令牌標識的另一個實例中導入快照。 |


### x bwh snapshot create

創建快照。


- **Usage**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

獲取快照列表。


- **Usage**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

通過文件名刪除快照。


- **Usage**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

通過文件名還原快照。


- **Usage**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

設置或刪除粘性屬性。


- **Usage**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

禁用設置或刪除粘性屬性的功能。


- **Usage**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

生成一個令牌，可以將快照轉移到另一個實例。


- **Usage**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

從 VEID 和令牌標識的另一個實例中導入快照。


- **Usage**:

```sh
x bwh snapshot import
```