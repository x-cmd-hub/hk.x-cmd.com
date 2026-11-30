---
url: /mod/openclaw/cookbook-5.md
---

# 配置 Telegram 機器人

::: danger ⚠️ 安全提示
OpenClaw 是一個強大的 AI Agent（智能體）平台，具備執行復雜任務的能力。<br>為防止智能體失控或持續運行，X-CMD 提供了"最後手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

該工具可作為"緊急制動"手段，可執行以下操作：
- 強制熔斷：立即終止所有相關的智能體進程；
- 數據保全：歸檔智能體的記憶數據；
- 徹底清理：清除原始運行目錄，根除其自動恢復運行的風險。

相關閲讀：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 發佈 0.7.15，一句命令殺死所有運行的 Agent](https://x-cmd.com/blog/260201)
:::


本期教程將從零搭建 openclaw 環境，並綁定 Telegram bot 作為聊天入口。

## (第一步) 創建 Telegram 機器人

1. 添加 [BotFather](https://t.me/botfather) channel

2. 發送 /newbot 指令，按提示設置機器人名稱和用户名（必須以bot結尾）。
- 創建成功後，BotFather 會提供一串API Token，複製並保存好。

![BotFather](/image/mod/openclaw.5_1.webp)

## (第二步) 安裝 openclaw 並配置

```bash
x openclaw --install
```

進入 openclaw 的交互初始化配置

```bash
x openclaw onboard
```

僅設置使用的 AI 模型

![初始化配置](/image/mod/openclaw.6_4.webp)

在選擇聊天 channel "Telegram" 並輸入 telegram bot token。

![選擇聊天 Telegram channel](/image/mod/openclaw.5_2.webp)

其餘配置按照需要進行添加

完成初始化配置後，進入網頁 Chat 界面，發送消息測試 AI 模型是否正常工作

![初始化配置完成,進入 Web UI](/image/mod/openclaw.6_6.webp)

PS: 如果沒出現上圖的選擇 UI，説明服務啓動失敗，可執行下面的命令，手動啓動服務並顯示日誌

```bash
# 如果沒有正常啓動運行下列命令
x openclaw gateway --port 18789 --verbose # 關閉終端服務也將停止

# 在後台啓動服務
x openclaw gateway --port 18789 --verbose & # 關閉終端服務繼續運行
```

在終端或網頁發送消息，測試設置的 AI 模型是否正常工作

![發送消息測試 AI 模型是否正常工作](/image/mod/openclaw.6_7.webp)

## Telegram bot 與 openclaw 進行配對

- 默認情況下 OpenClaw bot 是非公開機器人。需要進行消息配對之後才能正常使用。
1. 在 telegram bot 聊天中發送 /start，bot 會返回匹配碼，根據提示運行以下命令。
```bash
openclaw pairing approve telegram <code>
```
![telegram 匹配碼](/image/mod/openclaw.5_3.webp)

![openclaw 配對結果](/image/mod/openclaw.5_4.webp)

2. 到此全部流程都已經完成了，可以開始愉快的跟 AI bot 進行溝通了。

![開始聊天](/image/mod/openclaw.5_5.webp)


最後給大家介紹常用的幾個命令

```bash
openclaw gateway                 # 啓動服務
openclaw gateway stop            # 關閉服務
openclaw gateway restart         # 重啓服務
```
