---
url: /mod/openclaw/cookbook-6.md
---

# 配置飛書機器人

::: danger ⚠️ 安全提示
OpenClaw（原名 Clawdbot ）與智能體相關功能可能存在一定風險。<br>為防止智能體失控或持續運行，X-CMD 提供了“最後手段”工具 [`x gram`](https://x-cmd.com/mod/gram)。

該工具可作為“緊急制動”手段，可執行以下操作：
- 強制熔斷：立即終止所有相關的智能體進程；
- 數據保全：歸檔智能體的記憶數據；
- 徹底清理：清除原始運行目錄，根除其自動恢復運行的風險。

相關閲讀：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 發佈 0.7.15，一句命令殺死所有運行的 Agent](https://x-cmd.com/blog/260201)
:::


本期教程將從零搭建 OpenClaw 環境，搭配 `@m1heng-clawd/feishu` 插件用於連接飛書和 OpenClaw，達到在飛書上直接指揮 OpenClaw 的目的。

## (第一步) 創建飛書機器人

1. 進入飛書開發者後台

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. 創建機器人應用併發布

![創建機器人應用](/image/mod/openclaw.6_1.webp)

3. 查看應用，獲取 AppID 和 App Secret

![獲取 AppID 和 App Secret](/image/mod/openclaw.6_2.webp)

4. 記錄後續需要使用 AppID 和 App Secret

![記錄 AppID 和 App Secret](/image/mod/openclaw.6_3.webp)

## (第二部) 安裝 OpenClaw 並配置

```bash
x openclaw --install
```

進入 OpenClaw 的交互初始化配置

```bash
openclaw onboard
```

僅設置使用的 AI 模型

![初始化配置](/image/mod/openclaw.6_4.webp)

在選擇聊天 channel "Skip for now" 進行跳過

![選擇聊天 channel](/image/mod/openclaw.6_5.webp)

其餘配置按照需要進行添加

完成初始化配置後，進入網頁 Chat 界面，發送消息測試 AI 模型是否正常工作

![初始化配置完成,進入 Web UI](/image/mod/openclaw.6_6.webp)

PS: 如果沒出現上圖的選擇 UI，説明服務啓動失敗，可執行下面的命令，手動啓動服務查看日誌

```bash
openclaw gateway --port 18789 --verbose
```

在終端或網頁發送消息，測試設置的 AI 模型是否正常工作

![發送消息測試 AI 模型是否正常工作](/image/mod/openclaw.6_7.webp)

## (第三步) 安裝 `@m1heng-clawd/feishu` 插件，添加飛書 channel

```bash
openclaw plugins install @m1heng-clawd/feishu
```

將獲取的 AppID 和 App Secret 進行配置

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![配置飛書機器人蔘數](/image/mod/openclaw.6_8.webp)

完成後重啓，生效

```bash
openclaw gateway restart
```

在飛書中找到機器人應用，開啓聊天

![在飛書中找到機器人應用，開啓聊天](/image/mod/openclaw.6_9.webp)

![開啓聊天](/image/mod/openclaw.6_10.webp)


最後給大家介紹常用的幾個命令

```bash
openclaw gateway                 # 啓動服務
openclaw gateway stop            # 關閉服務
openclaw gateway restart         # 重啓服務
```
