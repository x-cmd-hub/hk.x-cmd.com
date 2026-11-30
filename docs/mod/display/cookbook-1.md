---
url: /mod/display/cookbook-1.md
---

# 多個顯示器傻傻分不清？x display 一個表格全列出來

接了多個顯示器的時候，想搞清楚哪個是哪個、分辨率多少、走的什麼接口——得去翻系統設置，點來點去找半天。調試顯示問題的時候更頭疼，想看各屏實時亮度，macOS 也沒有直接的命令。

`x display` 把這些信息理清楚直接輸出，一個表格全有。

## 快速上手

```bash
x display          # 詳細信息 + 緊湊表格
```

![x display](/image/mod/display.1_1.webp)

兩種模式按需切換：

- **`x display`**：詳細信息和緊湊表格一起輸出，信息最全
- **`x display ls`**：只看緊湊表格——分辨率、刷新率、連接方式、主顯示器標記
- **`x display stat`**：看各屏的實時亮度

## 常見問題

### Q: 為什麼 info 顯示的分辨率和實際不一樣？

macOS Retina 顯示器有「邏輯分辨率」和「物理像素分辨率」兩個概念。系統設置裏看到的是邏輯分辨率（如 2560x1440），而 `x display info` 會同時顯示像素分辨率（如 5120x2880）。兩者是 2x 的關係，不是顯示有誤。

### Q: stat 裏看不到某個屏幕的亮度？

`x display stat` 通過 CoreDisplay API（macOS）或 xrandr（Linux）獲取亮度。部分外接顯示器不支持亮度查詢（尤其走 HDMI 的老舊型號），這種情況下該屏幕的亮度值會缺失。詳見上方「DDC/CI 與亮度控制」章節。

### Q: 連接方式有哪些？

`x display` 會顯示顯示器的連接方式，常見類型包括：**HDMI**、**USB-C / DisplayPort**（USB-C Alt Mode）、**Thunderbolt**。具體顯示什麼取決於顯示器和線纜的實際連接方式，macOS 通過 `system_profiler` 獲取這些信息。

### Q: 熱插拔顯示器後 ls 裏看不到新屏幕？

顯示器數據有緩存。熱插拔後使用 `--fresh` 參數強制刷新：

```bash
x display ls --fresh       # 重新檢測所有顯示器
```
