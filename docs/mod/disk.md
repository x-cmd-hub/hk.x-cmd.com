---
url: /mod/disk.md
---
# x disk

磁盤工具：設備管理與掛載/卸載，跨平台統一輸出，支持 TTY 彩色輸出與 --tsv 機器可讀格式


::: tip 磁盤工具，包含設備管理和掛載/卸載操作
跨平台統一輸出格式，支持 TTY 彩色輸出和 --tsv 機器可讀格式。
:::


## Examples

示例: 顯示完整磁盤概覽（info + stat 表格）

```sh
x disk
```

示例: 僅顯示磁盤硬件信息

```sh
x disk info
```

示例: 顯示基本磁盤信息

```sh
x disk info --simple
```

示例: 強制刷新緩存，重新獲取磁盤信息

```sh
x disk info --fresh
```

示例: 顯示文件系統使用率表格

```sh
x disk stat
```

示例: TSV 格式輸出（腳本友好）

```sh
x disk stat --tsv
```

示例: 列出磁盤和分區

```sh
x disk ls
```

示例: 彈出所有可移動磁盤

```sh
x disk eject
```

示例: 彈出指定磁盤設備

```sh
x disk eject /dev/disk3
```

示例: 掛載設備到掛載點

```sh
x disk mount /dev/sdb1 /mnt/usb
```

示例: 以指定選項掛載設備

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

示例: 卸載已掛載的文件系統

```sh
x disk umount /mnt/usb
```

示例: 懶惰卸載（即使忙碌也運行）

```sh
x disk umount --lazy /mnt/usb
```

示例: 以只讀模式重新掛載

```sh
x disk remount /mnt/usb ro
```

示例: 以讀寫模式重新掛載

```sh
x disk remount /mnt/usb rw
```

示例: 列出所有可用設備及其掛載狀態

```sh
x disk device ls
```

示例: 顯示設備詳細信息

```sh
x disk device info /dev/sdb
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x disk sum](/mod/disk/sum.md) | 先顯示物理磁盤硬件信息，再顯示按物理磁盤分組的文件系統使用率表格（等同於運行 "x disk"） |
| [x disk info](/mod/disk/info.md) | 僅顯示靜態磁盤硬件信息——不含使用率統計。 |
| [x disk stat](/mod/disk/stat.md) | 緊湊表格格式顯示文件系統使用率，按物理磁盤分組。 |
| [x disk ls](/mod/disk/ls.md) | 顯示磁盤和分區的緊湊表格列表。 |
| [x disk eject](/mod/disk/eject.md) | 彈出可移動介質（U盤、光盤等）。 |
| [x disk mount](/mod/disk/mount.md) | 掛載設備到掛載點目錄。 |
| [x disk umount](/mod/disk/umount.md) | 卸載已掛載的文件系統。 |
| [x disk remount](/mod/disk/remount.md) | 以不同選項重新掛載文件系統。 |
| [x disk device](/mod/disk/device.md) | 列出或檢查可用塊設備。 |
