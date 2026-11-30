---
url: /mod/wifi/cookbook-1.md
---

# 不只是看 WiFi 信息，還能掃描、連網、管密碼

macOS 上操作 WiFi 的命令又長又難記——`networksetup` 掃個網要一長串參數，`airport` 連網還得先找到它的路徑。做現場運維或者幫別人排查網絡問題，根本記不住這些命令。

`x wifi` 不只是看信息，還能掃描、連網、管理已保存的網絡。信號強度還帶顏色標記，不用猜哪個信號好。

## 快速上手

```bash
x wifi                        # 網卡信息 + 可用網絡
```

![x wifi](/image/mod/wifi.1_1.webp)

按用途分了幾個子命令：

- **`x wifi`**：網卡信息 + 可用網絡列表，快速瞭解當前 WiFi 環境
- **`x wifi scan`**：掃描附近的 AP，信號強度帶顏色標記
- **`x wifi connect SSID password`**：直接連接 WiFi
- **`x wifi prefer ls`**：查看系統已保存的網絡列表

## 常見問題

### Q: scan 出來很多 SSID 顯示 `<redacted>` 怎麼辦？

這是 macOS 的隱私限制。從 macOS 10.15 開始，未啓用定位服務的應用無法獲取 WiFi SSID。解決方法：在「系統設置 → 隱私與安全 → 定位服務」中，為你使用的終端應用（Terminal、iTerm2 等）啓用定位服務。

### Q: stat 和 scan 有什麼區別？

- **`x wifi stat`**：顯示所有可用網絡（當前連接 + 掃描到的），當前連接在 CUR 列用 `*` 標記，附帶網卡類型和狀態信息
- **`x wifi scan`**：只掃附近網絡，額外顯示 SAVED 列標記已知/首選網絡
- 簡單説：stat 側重"當前連了什麼"，scan 側重"周圍有什麼"

### Q: 如何連接企業網絡（EAP / 802.1X）？

`x wifi connect` 目前只支持 WPA/WPA2 Personal（即普通密碼認證），不支持企業級的 EAP/802.1X 認證（如 PEAP、EAP-TLS、EAP-TTLS 等）。
