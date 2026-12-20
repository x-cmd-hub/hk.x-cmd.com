---
url: /mod/wifi.md
---
# x wifi

WiFi 工具：多種模式（x wifi、x wifi info、x wifi stat、x wifi scan、x wifi connect 等），跨平台，支持 TTY 彩色輸出


::: tip WiFi 工具多種模式：
- "x wifi"（默認 = sum）：接口硬件信息 + 所有可用網絡表格
- "x wifi info"：WiFi 適配器硬件信息（網卡類型、MAC、固件、PHY 模式）
- "x wifi stat"：緊湊表格顯示所有可用網絡（當前 + 掃描到的），

  當前連接用 * 標記，類似 "x disk stat"
- "x wifi scan"：掃描附近網絡，SAVED 列顯示已知網絡
- "x wifi connect"：連接 WiFi 網絡
- "x wifi enable/disable"：開啓/關閉 WiFi
- "x wifi prefer"：管理已保存/首選網絡

跨平台（macOS/Linux/Windows），支持 TTY 彩色輸出。
:::


## Examples

示例: 顯示完整 WiFi 概覽（info + 網絡表格）

```sh
x wifi
```

示例: 強制刷新緩存，重新獲取 WiFi 信息

```sh
x wifi info --fresh
```

示例: 顯示所有可用網絡表格

```sh
x wifi stat
```

示例: 掃描附近 WiFi 網絡

```sh
x wifi scan
```

示例: 連接到加密網絡

```sh
x wifi connect MyNetwork mypassword
```

示例: 列出已保存的網絡

```sh
x wifi prefer ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wifi sum](/mod/wifi/sum.md) | 顯示完整 WiFi 概覽（等同於直接運行 "x wifi"）。 |
| [x wifi info](/mod/wifi/info.md) | WiFi 適配器硬件信息。加 --simple 僅顯示接口/網卡/MAC/狀態。 |
| [x wifi stat](/mod/wifi/stat.md) | 所有可用網絡緊湊表格。信號着色：綠/青/黃/紅。 |
| [x wifi scan](/mod/wifi/scan.md) | 掃描附近網絡：SSID、PHY、頻道、安全、SAVED（* = 已知）、信號。 |
| [x wifi connect](/mod/wifi/connect.md) | 通過 SSID 連接 WiFi。加密網絡需提供密碼。 |
| [x wifi enable](/mod/wifi/enable.md) | 開啓 WiFi。 |
| [x wifi disable](/mod/wifi/disable.md) | 關閉 WiFi。 |
| [x wifi prefer](/mod/wifi/prefer.md) | 管理已保存網絡。ls: 列出, forget &lt;SSID&gt;: 移除。 |
