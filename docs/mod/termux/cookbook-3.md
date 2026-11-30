---
url: /mod/termux/cookbook-3.md
---

# Termux API 高效用法

[Termux:API](https://github.com/termux/termux-api) 為 Termux 提供了訪問 Android 系統功能的接口，使用户可以通過命令列控制設備的一些硬件能力，如電池信息、震動、短信、TTS 朗讀等。然而原生命令較為分散，使用上存在一定門檻。

`x-cmd` 對這些功能進行了封裝，統一整合為 `m` 命令集，使相關操作更易於調用和記憶，對新手用户更加友好。


## 使用案例

### 📊 `m info`: 獲取 Termux 系統環境信息

顯示包括 Android 版本、CPU 架構、應用權限、包版本等內容，一目瞭然，適合診斷、調試與反饋。
```bash
m info
```
![info](/image/mod/termux_info.webp)
### 2. 🎙️ `m say`：讓終端開口説話

調用系統語音引擎朗讀指定內容（需設備支持 TTS）。
```bash
m say "你好，Termux 用户"
```
> 適用於語音提醒、提示助手，甚至是“會説話”的自動化腳本。只要系統支持語音（大多數 Android 設備已預裝），即可開口發聲！

### 💬 `m sms`: 終端操控短信

無需第三方 App，通過命令列直接讀寫手機短信：

```bash
m sms ls                    # 讀取最近短信
m sms send -n <phone> "你好"   # 發送短信
```

默認讀取最近 100 條短信，結構清晰、輸出整潔。適合自動備份、內容監控、測試自動化等場景。
![sms](/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: 掌控電池狀態

實時查看電池狀態：x-cmd 會以結構化方式顯示當前電池百分比、是否在充電、健康狀況、電壓等信息。

```bash
m battery
```

適用於遠程監控、低電判斷、腳本觸發等場景。例如，你可以寫一個腳本，在電量低於 15% 時發出通知或自動執行某個命令。
![battery](/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: 終端打開網頁與文件

打開本地文件或在線鏈接：
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

專注網頁跳轉：

```bash
m br baidu.com
```

###  📳 m vibrate: 控制手機震動

讓手機震動指定時長（單位：毫秒），默認 200ms。
```bash
m vibrate              # 默認震動 200ms
m vibrate 1000         # 震動 1 秒m vibrate -f 3000      # 強制震動 3 秒（即使靜音）
```

## 如何安裝 Termux:API

最佳流程:

1. **先安裝 Termux:API** 這個應用（ Termux官方推薦採用 f-droid 應用商店下載, 或者 [Termux:API 插件](https://github.com/termux/termux-api/releases) ）
2. **再安裝 Termux 主應用** ( Termux官方 推薦採用 f-droid 應用商店下載, 或者 [Termux 主應用](https://github.com/termux/termux-app/releases) )
3. 按照順序啓動 **Termux:API** 和 **Termux App**。
4. 在 Termux 終端中安裝 termux-api (使用 termux pkg 安裝)
```bash
pkg update
pkg install termux-api
```

**注意事項：**
1. **權限管理**
   Termux 應用會根據功能需要申請相關權限，請按需授予。
2. **後台運行要求**
   - 必須同時保持 **Termux:API** 和 **Termux** 主應用在後台運行
   - **運行機制説明**：
     - Termux 主應用（Client）通過 `termux-api` 工具包與 Termux:API（Server）交互
     - Termux:API 作為服務端提供系統級功能支持
   - **關鍵要求**：使用 `termux-api` 功能時，必須確保 Termux:API 應用處於活躍狀態
> 📌 **提示**：部分安卓系統可能會限制後台服務。

## 總結：更高效地調用 Termux 與 Android 功能
Termux 本身已具備訪問 Android 系統能力的接口，但使用相對分散。通過 x-cmd 提供的 m 命令封裝，用户可以在不記憶複雜命令的前提下，快速調用語音、短信、電池、震動等功能。

這一工具適合希望將 Termux 用於自動化腳本、系統監控、數據提醒等場景的開發者或終端用户，提升了實際可用性和操作效率。

