---
url: /mod/display.md
---
# x display

顯示器工具四種模式：
- "x display"（默認 = sum）：詳細顯示器信息 + 緊湊顯示器表格
- "x display info"：key:value 格式的詳細顯示器屬性

  （名稱、類型、分辨率、刷新率、連接方式、序列號、產品/廠商 ID）
- "x display ls"：緊湊表格（DISPLAY、TYPE、RESOLUTION、REFRESH、CONNECTION）
- "x display stat"：實時顯示器狀態（亮度）

跨平台（macOS/Linux/Windows），支持 TTY 彩色輸出。

數據來源：

  macOS — system_profiler SPDisplaysDataType（文本 + JSON）

  Linux — xrandr（/sys/class/drm 作為後備）

  Windows — wmic Win32_DesktopMonitor

## Examples

示例: 顯示完整顯示器概覽（info + ls 表格）

```sh
x display
```

示例: 僅顯示顯示器詳細信息

```sh
x display info
```

示例: 強制刷新緩存，重新獲取顯示器信息

```sh
x display info --fresh
```

示例: 緊湊表格列出顯示器

```sh
x display ls
```

示例: 顯示實時亮度狀態

```sh
x display stat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x display sum](/mod/display/sum.md) | 顯示完整顯示器概覽（等同於 x display）。 |
| [x display info](/mod/display/info.md) | 以 key:value 格式顯示詳細顯示器屬性。 |
| [x display ls](/mod/display/ls.md) | 顯示緊湊表格。 |
| [x display stat](/mod/display/stat.md) | 顯示實時顯示器狀態。 |
