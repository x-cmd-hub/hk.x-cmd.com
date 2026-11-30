---
url: /mod/disk/cookbook-1.md
---

# APFS 五六個卷別再懵了，x disk 按物理盤分組給你看

macOS 上 `df` 最煩的就是 APFS 容器會把一塊盤拆成好幾個卷——df 出來五六個掛載點，加起來超過盤的實際容量，看着就懵。到底哪塊盤滿了？算都算不明白。

`x disk stat` 按「物理磁盤」分組，同一個 APFS 容器的卷自動合併，不用自己心算哪些卷是同一塊盤，一眼看懂每塊盤的真實使用率。

## 快速上手

```bash
x disk          # 硬件信息 + 使用率表格
```

![x disk](/image/mod/disk.1_1.webp)

常用子命令：

- **`x disk`**：硬件信息（型號、SMART 狀態、分區表）+ 使用率表格，最全面
- **`x disk stat`**：只看使用率，按物理磁盤分組，APFS 卷自動合併
- **`x disk ls`**：列出所有磁盤和分區，結構清晰
- **`x disk mount`**：掛載設備到指定目錄
- **`x disk umount`**：卸載已掛載的文件系統
- **`x disk device`**：列出或檢查可用塊設備

## 常見問題

### Q: 為什麼 df 和 x disk stat 顯示的容量不一樣？

因為 APFS 容器的緣故。一塊物理盤被 APFS 拆成 Data、Home、VM 等多個卷，`df` 會逐個顯示，容易重複計算。`x disk stat` 按「物理磁盤」分組，同一 APFS 容器的卷自動合併，直接反映每塊盤的真實使用率。

### Q: stat 和 ls 該看哪個？

- **`x disk stat`**：看使用率——每塊盤用了多少、還剩多少，按物理磁盤分組
- **`x disk ls`**：看結構——每塊盤有哪些分區，macOS 上等同 `diskutil list`，Linux 上等同 `lsblk`
- **`x disk`**（默認）：硬件信息 + 使用率一起看

### Q: 怎麼安全彈出 U 盤？

`x disk eject` 會安全彈出可移動介質。無參數時彈出所有可移動磁盤，也可以指定設備名（`/dev/disk3`）或掛載路徑（`/Volumes/USB`）。macOS 上使用 `diskutil eject`，Linux 上優先使用 `udisksctl`。
