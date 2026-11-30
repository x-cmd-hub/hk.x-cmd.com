---
url: /mod/free/cookbook-2.md
---

# macOS 內存模型深度解析 | x free 設計哲學

## 為什麼 macOS 的內存這麼複雜？

如果你用過 Linux 的 `free` 命令再看 macOS 的 `vm_stat`，會感到困惑——為什麼 macOS 的內存統計如此混亂？`wired`、`active`、`inactive`、`speculative`、`throttled`、`purgeable`、`occupied`……這些術語讓人頭大。

**根本原因在於 macOS 採用了複雜的內存壓縮和分層緩存機制。**

Linux 採用簡單的 Swap（交換到磁盤）策略，而 macOS 為了兼顧性能和 SSD 壽命，引入了內存壓縮器（Memory Compressor）——將不活躍的內存頁壓縮後保留在內存中，而非直接寫入磁盤。

## 核心洞察：x-cmd 的恆等式模型

**首先聲明：這不是 macOS 官方文檔中的模型，而是 x-cmd 團隊原創的內存理解框架。**

面對 macOS 複雜的內存統計，我們整理出了一個**簡潔的恆等式**：

```
app + purgeable + cache = active + inactive + spec
```

這個等式的深刻含義：
- **Detail 層（左）**：從**用途**角度理解內存——應用數據、可清除緩存、文件緩存
- **vm_stat 層（右）**：從**狀態**角度理解內存——活躍頁、不活躍頁、預讀頁

**為什麼這個恆等式很重要？**

它建立了兩種視角之間的**數學映射關係**。用户可以在 Detail 層理解"我的內存被用來做什麼"（應用、緩存、可回收），同時知道這些內存對應於 vm_stat 層的哪些物理狀態。

**這個模型的價值**：
- **避免信息過載**：從 vm_stat 的 10+ 個字段簡化到 6 個概念
- **保留核心 insight**：哪些內存是用户數據、哪些可回收、哪些是系統保留
- **可驗證性**：雖然存在 1-2% 的統計誤差，但恆等式基本成立，證明模型是可靠的

## Detail 層與 vm_stat 層：內存的雙重表示

`x free` 的設計核心是**雙層表示**：

```
Detail 層（概念抽象）：wired  compressed  app  purgeable  cache  available
                           ↓         ↓      ↓        ↓       ↓         ↓
vm_stat 層（物理計數）：wired   occupied    -        -       -   spec+throt+free
```

### Detail 層：面向用户的概念視圖

這一層回答**"內存被用來做什麼"**：

| 字段 | 含義 | UI 隱喻 |
|------|------|---------|
| **wired** | 內核保留內存（Pages wired down） | 🔴 **紅色** - 完全鎖定，不可回收 |
| **compressed** | 已壓縮的數據 | 🔴 **紅色** - 已佔用，雖壓縮但仍鎖定 |
| **app** | 應用工作集 | 🔴 **紅色** - 活躍使用的應用內存 |
| **purgeable** | 可清除緩存 | 🟢 **綠色** + **下劃線** - 可回收標記 |
| **cache** | 文件緩存 | 🟢 **綠色** + **下劃線** - 可回收標記 |
| **available** | 立即可分配 | 🟢 **綠色** - 真正的"空閒" |

**顏色設計的含義：**
- 🔴 **紅色 = 當前正在佔用**：表示這部分內存當前被系統或應用使用
- 🟢 **綠色 = 空閒或大概率可回收**：`purgeable`、`cache`、`available` 以及 vm_stat 層的 `free/spec/throt`
- **下劃線 = 求和關係**：`purgeable + cache + app = active + inactive`

**關於 app 顏色的説明：**
雖然理論上部分 app 內存（inactive）可以被壓縮或 swap，但由於我們無法準確區分 active/inactive app（估算誤差可能導致不等於 total），為了保守起見，`app` 被標記為紅色，**不計入 `reusable`**。只有明確可回收的 `purgeable` 和 `cache` 才計入 reusable。

### vm_stat 層：原始計數器視圖

這一層展示**底層 vm_stat 命令的原始計數器**：

| 字段 | 對應 Pages | 説明 |
|------|------------|------|
| **wired** | Pages wired down | 同 Detail 層 |
| **compressed** | Pages occupied by compressor | 壓縮器佔用的物理頁 |
| **active** | Pages active | 最近活躍的匿名頁 |
| **inactive** | Pages inactive | 不活躍但未被壓縮的頁 |
| **free** | Pages free | 完全空閒 |
| **spec** | Pages speculative | 預分配頁 |
| **throt** | Pages throttled | 節流頁（後台應用限制） |

### Detail 層字段詳解

| 字段 | 計算公式 | 詳細説明 |
|------|----------|----------|
| **hardware** | `hw.memsize - hw.memsize_usable` | **硬件保留內存**。被固件、GPU、EFI 等硬件永久佔用的內存，操作系統無法管理或使用。在 128GiB 內存的 Mac 上，通常保留約 1.8-1.9 GiB |
| **wired** | `Pages wired down` | **內核保留內存**。包含內核代碼、驅動、關鍵數據結構以及被 `mlock()` 鎖定的用户內存。這部分內存**不能被交換或壓縮**。系統內存壓力時，wired 是唯一完全不可回收的部分 |
| **compressed** | `Pages occupied by compressor` | **已壓縮數據佔用**。被內存壓縮器壓縮後佔用的物理頁。雖壓縮但仍處於佔用狀態，不能用於其他用途 |
| **app** | `Anonymous pages - Pages purgeable` | **應用工作集**。應用實際使用的匿名內存（不包括可清除部分）。標記為紅色因為無法準確區分可回收部分 |
| **purgeable** | `Pages purgeable` | **可清除緩存**。應用標記的可清除內存，系統內存壓力時可被清除或換出。屬於可回收內存 |
| **cache** | `File-backed pages` | **文件緩存**。從文件映射的內存頁，可被回收以釋放內存。屬於可回收內存 |
| **available** | `Pages free + Pages throttled` | **立即可分配**。真正的空閒內存（不包含 speculative）。這是系統可立即分配給新請求的內存 |

**為什麼 Detail 層的 `purgeable/cache` 在 vm_stat 層沒有直接對應？**

因為它們散佈在 `active/inactive` 中——macOS 的可清除內存是一種**標記**，而非獨立的頁類型。`vm_stat` 看到的是物理頁狀態，而 `purgeable` 是一種邏輯屬性。

## 恆等式：數據一致性的數學表達

```
total ≈ wired + compressed + app + purgeable + cache + available
available = free + spec + throt
app + purgeable + cache = active + inactive  (Detail 層求和 = vm_stat 層求和)
```

最後一行就是 `x free` 中下劃線標記的深意：**通過視覺對齊和數學恆等式，建立 Detail 層和 vm_stat 層之間的映射關係**。

## 設計哲學：為什麼選擇這些概念？

### 1. 定位：中間層設計

`x free` 的定位是：**比圖形界面（活動監視器）更專業，比 `vm_stat` 更易懂**。

| 工具 | 特點 | 問題 |
|------|------|------|
| 活動監視器 | 過於簡化，只顯示 App/聯動/壓縮/已使用 | 信息不足，無法理解內存去向 |
| vm_stat | 過於底層，全是 Pages 計數 | 難以理解，概念抽象 |
| **x free** | 中間層，既專業又可理解 | ✅ 平衡專業性與可讀性 |

### 2. 命名以 vm_stat 為錨點

命名原則：**直接使用 vm_stat 術語，避免引入不必要的新概念**。

| x free 字段 | 來源 | 為什麼不創造新術語？ |
|-------------|------|----------------------|
| `wired` | `Pages wired down` | 直接使用，用户可對照 vm_stat |
| `compressed` | `Pages occupied by compressor` | 直接使用，清晰明確 |
| `free` | `Pages free` | 直接使用，與系統一致 |
| `spec` | `Pages speculative` | 縮寫但可識別 |

**刻意避免的術語**：
- 不引入 Linux 的 `buff/cache`、`shared` 等概念（避免跨平台混淆）
- 不創造脱離 vm_stat 的全新術語體系（保持可對照性）

### 3. Detail 層引入有限易懂概念

在 vm_stat 基礎上，僅引入 3 個新概念：

| 新概念 | 含義 | 引入原因 |
|--------|------|----------|
| **reusable** | 可回收內存（purgeable + cache + available） | 避免與 vm_stat 的 `free` 和 Detail 的 `available` 混淆 |
| **app** | 應用工作集（Anonymous - purgeable） | 比 `anonymous` 更直觀，避免 Linux `anon` 概念 |
| **cache** | 文件緩存（File-backed pages） | 直觀易懂，雖與 Linux 類似但實現不同 |

**為什麼不引入更多概念？**
- 每增加一個概念就增加認知負擔
- 目標是在"完整理解"和"易於理解"之間找到平衡點

### 4. 恆等式（約等）的價值

**問題**：為什麼允許 1-2% 的誤差，而不是精確相等？

**答案**：
1. **物理現實**：vm_stat 不是原子快照，各計數器採集有時間差
2. **內核動態**：採集期間內核可能在分配/回收內存
3. **模型價值**：儘管有約等，但恆等式幫助用户建立**完整的內存概念模型**

```
app + purgeable + cache ≈ active + inactive + spec
```

這個約等式通過**下劃線視覺提示**，讓用户理解：**同一物理內存，在不同抽象層有不同表示**。

**設計取捨**：
- 精確性 vs 可理解性：選擇後者
- 完整性 vs 簡潔性：通過分層（Mem/Detail/vm_stat）實現兩者兼顧

### 設計原則總結

```
┌─────────────────────────────────────────────────────────┐
│  x free 設計原則                                         │
├─────────────────────────────────────────────────────────┤
│  1. 中間層定位：專業 < x free < 底層                     │
│  2. 命名錨定：直接使用 vm_stat 術語                      │
│  3. 有限概念：僅引入 3 個必要新概念                      │
│  4. 約等有價值：建立概念模型比精確更重要                 │
│  5. 視覺隱喻：顏色 + 下劃線 = 信息密度最大化             │
└─────────────────────────────────────────────────────────┘
```

### 設計演進：從 Identity 驗證失敗到 Hardware 列的誕生

**這不是誤差，而是一個設計故事的縮影。**

在 `x free` 早期版本中，我們依賴一個核心恆等式驗證數據正確性：
```
app + purgeable + cache = active + inactive
```

在 **32GiB 的 Mac** 上，這個等式看起來"基本成立"——誤差只有幾百 MiB，在可接受範圍內，我們認為是統計時序差異或內核動態分配導致的。

但當我們把代碼部署到 **128GiB 的 Mac** 上時，問題暴露無遺：
- `vm_stat` 所有計數器加起來只有 **~126GiB**
- **少了整整 1.9GiB**（不是幾百 MiB！）
- 如果這是統計誤差，那比例高達 **1.5%**，完全不可接受

**排查過程**：
1. **懷疑計算錯誤**：檢查 AWK 腳本，確認沒有溢出或舍入問題
2. **懷疑 vm_stat 遺漏**：對比 `vm_stat` 和 `sysctl hw.memsize`，發現後者確實是 128GiB
3. **關鍵發現**：`sysctl hw.memsize_usable` 返回 **126.1GiB**
4. **真相大白**：`hw.memsize - hw.memsize_usable = 1.9GiB`，這正是缺失的部分

**什麼是 Hardware 保留內存？**
```
hw.memsize          : 128.0 GiB  (硬件總內存)
hw.memsize_usable   : 126.1 GiB  (操作系統可用內存)
hardware 保留      :   1.9 GiB  (固件/GPU/EFI 佔用)
```

**這部分內存去哪了？**
- **固件代碼**：EFI/UEFI 啓動時加載的固件保留區域
- **GPU 顯存映射**：集成顯卡或獨立顯卡預留的內存映射區域
- **系統管理區域**：Apple Silicon 的 Secure Enclave 等安全區域
- **內存對齊損耗**：大頁內存管理的對齊開銷

**為什麼 32GiB 機器上不明顯？**
- 32GiB 機器保留約 **0.8GiB**（2.5%）
- 128GiB 機器保留約 **1.9GiB**（1.5%）
- 絕對值差異大（0.8 vs 1.9），但比例相近
- 在 32GiB 上 0.8GiB 容易被當作"內核開銷"忽略

**設計決策：增加 hardware 列**

這個發現促使我們在 UI 中增加了 `hardware` 列：
- **顏色**：暗淡紅色（Dim Red）——表示"永久佔用，OS 無法管理"
- **位置**：最左列——表示"從 total 中首先扣除"
- **目的**：解釋為什麼 `vm_stat` 看不到全部內存

這就是 `x free` 的設計哲學：**不是掩蓋複雜性，而是清晰地展示覆雜性。**

## wired：特殊的內核內存

**wired 內存的特殊性**：

| 類型 | 可 swap | 可 compressed | 説明 |
|------|---------|---------------|------|
| **wired** | ❌ **NO** | ❌ **NO** | **內核鎖定，完全不可回收** |
| compressed | ❌ NO | ✅ 已壓縮 | 已在內存中壓縮 |
| app | ⚠️ 部分可以 | ✅ 部分可以 | inactive 部分可回收，但無法準確區分 |
| purgeable | ✅ 可以 | ✅ 可以 | 隨時可被清除 |
| cache | ✅ 可以 | ✅ 可以 | 文件緩存 |
| available | N/A | N/A | 本來就是空閒的 |

**顏色説明**：紅色僅表示"當前正在佔用"，不代表完全不可回收。但 `wired` 確實是唯一完全不可回收的，而 `app` 由於無法準確估算可回收部分，保守起見標記為紅色且不計入 `reusable`。

## UI 設計的哲學

`x free` 的界面設計遵循**"認知分層"**原則：

1. **首行 Mem/Swap**：最高概覽，回答"內存夠不夠用"
2. **Detail 層**：概念抽象，回答"內存被用來做什麼"
3. **vm_stat 層**：原始細節，回答"底層究竟怎麼統計的"

**縮進和空行的意義：**
- 2列縮進：將內容從行首"推入"，視覺上形成統一的閲讀區塊
- 空行分隔：在 `-c` 重複模式下，每次輸出之間有足夠的視覺間隙

**下劃線（underline）而非反色（reverse video）：**
- 反色過於突兀，會搶奪注意力
- 下劃線温和地提示"這是一個有數學關係的分組"

## 從 vm_stat 到 Detail：信息重編碼

原始 `vm_stat` 輸出：
```
Pages wired down: 823142
Pages occupied by compressor: 456789
Pages active: 1234567
Pages inactive: 987654
Pages speculative: 12345
Pages throttled: 0
Pages free: 567890
```

經過 `x free` 重編碼後：
```
wired  compressed  app       purgeable  cache   available
3.2 Gi  10.4 Gi     10.7 Gi   341 Mi     5.5 Gi  837.5 Mi
```

**重編碼的價值：**
- 從"頁計數"到"人類可讀單位"
- 從"原始狀態"到"概念用途"
- 從"孤立數字"到"顏色編碼的系統"

這就是 `x free` 的設計哲學：**讓複雜的 macOS 內存模型變得可理解、可推理、可決策**。
