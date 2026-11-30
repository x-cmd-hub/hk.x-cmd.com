---
url: /mod/free/cookbook-3.md
---

# Linux 內存模型與 x free 的解讀

## Linux 內存統計的真相

Linux 內核採用**機會主義緩存**策略：只要有空閒內存，就用來緩存文件數據；一旦應用需要內存，緩存會立即釋放。

`x free` 讀取 `/proc/meminfo` 提供內存概覽：

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## 字段含義

| 字段 | 來源 | 説明 |
|------|------|------|
| **total** | MemTotal | 總物理內存 |
| **used** | MemTotal - MemFree | 已使用內存（包含緩存） |
| **free** | MemFree | 完全空閒內存 |
| **shared** | Shmem | tmpfs 等共享內存 |
| **buff/cache** | Buffers + Cached | 文件緩存和緩衝區 |
| **available** | MemAvailable | 內核估算的可用內存 |

**關鍵理解**：`used` 高不代表內存緊張，因為 `buff/cache` 可以隨時回收。

## 恆等式

```
total = used + free
used  = 應用程序 + 內核數據 + buff/cache
available ≈ free + 可回收的 buff/cache
```

`available` 是內核估算值，通常小於 `free + buff/cache`，因為部分緩存是活躍文件頁，不能立即丟棄。

## 與 macOS 版本的差異

macOS 版本採用 **Detail/vm_stat 雙層視圖**處理複雜的內存壓縮模型，而 Linux 版本保持**單層標準格式**：

- Linux 沒有內存壓縮機制（compressed 列）
- Linux 的 `buff/cache` 相當於 macOS 的 `cache + purgeable`
- Linux 使用標準 `free` 命令格式，便於用户遷移

## 顏色編碼

| 元素 | 顏色 | 含義 |
|------|------|------|
| **Mem:/Swap:** 標籤 | 青色 | 內存標識 |
| **used** | 根據使用率變色 | >80% 紅色，50-80% 黃色，<50% 綠色 |
| **free/available** | 根據可用比例變色 | 充足綠色，緊張紅色 |
| **buff/cache** | 綠色 | 可回收緩存 |

顏色提示內存壓力程度，而非絕對可回收性。

## 什麼時候需要擔心

| 場景 | 判斷標準 | 建議 |
|------|----------|------|
| 🟢 **健康** | `available` > 20% total | 無需操作 |
| 🟡 **注意** | `available` < 10% total | 關注趨勢 |
| 🔴 **危險** | `available` < 5% total | 關閉應用或增加內存 |

**Swap 使用**：少量使用正常，>80% 説明內存嚴重不足。
