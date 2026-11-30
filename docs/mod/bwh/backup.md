---
url: /mod/bwh/backup.md
---
# x bwh backup

管理 VPS 的備份。

## Examples

列出當前 VPS 的所有可用備份。

```sh
x bwh backup list
```

將由 `<backupToken>` 標識的備份複製到快照。

```sh
x bwh backup copytosnapshot <backupToken>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | 獲取自動備份列表。 |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | 複製由 Backuptoken 識別的備份中的備份中的快照。 |


### x bwh backup list

獲取自動備份列表。


- **Usage**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

複製由 Backuptoken 識別的備份中的備份中的快照。


- **Usage**:

```sh
x bwh backup copytosnapshot
```