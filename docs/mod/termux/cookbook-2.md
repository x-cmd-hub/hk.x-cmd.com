---
url: /mod/termux/cookbook-2.md
---

# 用 Termux 構建便攜式 Linux 開發環境
## Termux + PRoot：在移動設備上運行 Linux 子系統
藉助 Termux 和 `proot-distro` 工具，用户可以在 Android 系統上運行多個主流 Linux 發行版（如 Ubuntu、Debian、Alpine 等），無需 root 權限即可獲得一個相對完整的 Linux 環境。通過 PRoot 技術模擬 `chroot`，這些發行版運行在用户空間中，具有一定的隔離性和可移植性。

為降低操作複雜度，`x-cmd` 對安裝、啓動、管理流程進行了封裝，用户可以通過更簡單的命令快速完成 Linux 子系統的部署。

---
## 什麼是 proot-distro？

`proot-distro` 是 Termux 推薦的 Linux 子系統管理工具，主要基於 **PRoot** 技術實現用户態的 Linux 容器環境，適用於不具備 root 權限的設備。

### 特性：
- **支持多種發行版**：如 Ubuntu、Debian、Fedora、Alpine 等
- **文件系統隔離**：各發行版擁有獨立的根目錄
- **基於用户空間運行**：不影響 Android 系統本身，無需修改系統分區
- **便於管理**：發行版數據全部位於 Termux 用户目錄，可靈活遷移與清理

### x-cmd 增強 proot-distro 使用體驗
`x-cmd` 提供瞭如 `m pd`（發行版管理）和 `m prun`（發行版運行）等封裝命令，幫助用户更直觀地操作 Linux 子系統。

- 一鍵安裝或刪除發行版
- 自動配置國內鏡像源（如適用）
- 簡化命令結構，統一命令體驗

> 在 Termux 中，`x-cmd` 默認提供了 `m` 命令作為 `x termux` 的別名，便於快速調用。下文命令均以 `m` 作為前綴示例。

**示例：安裝並運行 Ubuntu**
```bash
curl https://get.x-cmd.com | sh
m ubu  # 安裝並啓動 Ubuntu 子系統
```
**啓動其他 linux 環境**
```bash
m alp   # 啓動 Alpine
m fed   # 啓動 Fedora
```

## 核心命令講解：`m pd` 系列

`m pd` 是 `x termux pd` 的縮寫，代表 proot-distro 的管理入口，支持查看、安裝、刪除發行版等功能：
1. 查看支持的 Linux 發行版列表。
```bash
m pd ls
```
2. 安裝 Debian 子系統。
```bash
m pd install debian
```
3. 刪除 Ubuntu 子系統（即清理掉下載的 rootfs 和環境配置）。
```bash
m pd remove ubuntu
```
> 你可以把它理解為“包管理器”，只是它管理的是完整的發行版，而不是單個軟件包。

---
## proot-distro 中國區鏡像加速

由於部分 proot-distro 鏡像託管在 GitHub 等海外平台，在國內可能存在訪問緩慢的問題。為此，x-cmd 做了以下的努力：
```bash
#  使用 `cnpatch` 子命令加速中國地區下載速度
m pd cnpatch
```
1. **鏡像託管**：x-cmd 在 codeberg 上託管了 `proot-distro` 的鏡像
2. **優化下載**：由於 proot-distro 沒有提供換源的方案, 因此我們會在運行時複製 proot-distro 腳本, 並做一些改動, 使其可以從 **codeberg** 下載鏡像, 並同時採用 `aria2` 來確保斷點續傳和下載質量.

---

## 文件訪問：如何共享數據？
`proot-distro` 默認掛載了以下目錄：
* `~/storage`：Termux 授權後的 Android 外部存儲（如 Downloads、Pictures、DCIM 等）
* `~`：你的 Termux 主目錄

所以你可以在發行版中直接操作手機文件。例如：
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
這樣，你就能在 Ubuntu 中編輯你在手機上下載的文件，甚至用 `python` 處理照片、用 `ffmpeg` 轉碼視頻、用 `awk` 處理日誌數據……

## 總結：擴展 Termux 能力的實用工具鏈
結合 Termux 與 x-cmd 提供的封裝命令，用户可以在 Android 設備上快速部署並運行多個 Linux 子系統，適用於移動開發、遠程運維、學習測試等場景。整個過程不依賴 root 權限，配置流程簡化，適合對終端環境有一定使用需求的用户。
