---
url: /mod/gpu/cookbook-1.md
---

# macOS 上看 GPU 負載，終於不用來回翻了

macOS 上看 GPU 負載挺費勁——系統報告只有硬件信息，Activity Monitor 又看不到 GPU 利用率。跑模型或者調試圖形的時候，經常想知道 GPU 到底在不在幹活，但就是找不到一個地方同時看到硬件信息和當前負載。

`x gpu` 把硬件信息和實時負載合在一起了，一個命令全搞定。

## 快速上手

```bash
x gpu          # 硬件信息 + 實時負載
```

![x gpu](/image/mod/gpu.1_1.webp)

子命令按需拆分：

- **`x gpu`**：硬件信息 + 實時負載一起看，最全面
- **`x gpu info`**：只看硬件信息——GPU 型號、核心數、Metal 版本等靜態字段
- **`x gpu stat`**：只看實時負載——GPU 利用率和顯存佔用

## 常見問題

### Q: GPU 利用率包含哪些指標？

`x gpu stat` 輸出三個維度的利用率：**GPU 利用率**（整體計算負載）、**渲染器利用率**（渲染管線負載）、**Tiler 利用率**（頂點處理負載）。三個指標結合起來才能全面判斷 GPU 的工作狀態，單看一個可能誤判。

### Q: 為什麼 info 裏會顯示顯示器信息？

macOS 的 `system_profiler SPDisplaysDataType` 把 GPU 和顯示器信息放在一起報告，`x gpu info` 保留了這些信息，方便一次性評估整台機器的圖形能力——GPU 規格、Metal 能力、接了什麼顯示器，一個命令全看到。

### Q: Metal 能力字段和實際性能有什麼關係？

`raytracing: True` 表示硬件支持光線追蹤加速，但實際性能取決於 GPU 型號——M1 的光線追蹤性能遠低於 M3。這些字段更適合用來**判斷功能可用性**（能不能跑），而非評估性能高低（跑多快）。性能評估應看 `x gpu stat` 的實時利用率。

### Q: Linux 上 NVIDIA 顯卡的利用率數據為什麼讀不到？

`x gpu stat` 在 Linux 上通過 `/sys/class/drm/card*/device/` 讀取 `gpu_busy_percent` 和 `mem_busy_percent`，零依賴。但 NVIDIA 閉源驅動（`nvidia` 驅動模組）**不通過 DRM 子系統暴露完整的利用率數據**，`/sys/class/drm/` 下可能沒有對應條目或數據為空。

### Q: 雙 GPU 筆記本上核顯和獨顯的數據有什麼區別？

Linux 筆記本常見核顯（Intel/AMD）+ 獨顯（NVIDIA）的雙 GPU 配置。`x gpu` 會列出所有 `/sys/class/drm/` 下的顯卡設備，但要注意：

- 核顯的利用率數據通常完整可用
- 獨顯的利用率數據取決於驅動類型
- 切換活躍 GPU（如使用 `prime-run` 或 `optimus-manager`）後，建議用 `x gpu info --fresh` 強制刷新緩存
