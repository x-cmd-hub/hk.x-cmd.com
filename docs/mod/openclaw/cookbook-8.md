---
url: /mod/openclaw/cookbook-8.md
---

# 配置企業微信機器人

::: danger ⚠️ 安全提示
OpenClaw 是一個強大的 AI Agent（智能體）平台，具備執行復雜任務的能力。<br>為防止智能體失控或持續運行，X-CMD 提供了"最後手段"工具 [`x gram`](https://x-cmd.com/mod/gram)。

該工具可作為"緊急制動"手段，可執行以下操作：
- 強制熔斷：立即終止所有相關的智能體進程；
- 數據保全：歸檔智能體的記憶數據；
- 徹底清理：清除原始運行目錄，根除其自動恢復運行的風險。

相關閲讀：[[0201] 不要在 root 上使用 clawdbot openclaw！x-cmd 發佈 0.7.15，一句命令殺死所有運行的 Agent](https://x-cmd.com/blog/260201)
:::

本期教程將從零搭建 OpenClaw 環境，搭配 `@wecom/wecom-openclaw-plugin` 插件用於連接企業微信和 OpenClaw，達到在企業微信上直接指揮 OpenClaw 的目的。

::: info 長連接模式 - 無需服務器
企業微信支持 **WebSocket 長連接模式**，無需公網服務器、無需端口映射或反向代理。可以在本地電腦、內網環境、NAS 上運行。
:::

## (第一步) 創建企業微信智能機器人

1. 在企業微信客户端中，點擊「工作台」-「智能機器人」，然後「創建機器人」-「手動創建」，選擇 API 模式創建

![創建機器人](/image/mod/openclaw.8_1.webp)
![選擇 API 模式創建](/image/mod/openclaw.8_2.webp)

2. 選擇以「長連接」方式創建，獲取 **Bot ID** 和 **Secret**，記錄備用

![選擇長連接並獲取憑證](/image/mod/openclaw.8_3.webp)

## (第二步) 安裝 OpenClaw 並配置

大部分人已經安裝並配置好了 OpenClaw，這裏不做介紹，如果你還不會安裝、配置，可以點擊下方鏈接查看：

- [初始化配置](/mod/openclaw/cookbook-2.md)

## (第三步) 添加企業微信 channel

將獲取的 Bot ID 和 Secret 進行配置

```bash
x qywx init
```

![配置機器人](/image/mod/openclaw.8_4.webp)


連接企業微信

```bash
x openclaw --setup qywx
```

![連接企業微信](/image/mod/openclaw.8_5.webp)


發一條消息給你的機器人，就會收到一個配置密鑰，然後通過以下命令配對機器人：

```bash
x openclaw pairing approve wecom <pairing code>
```

![配對成功確認](/image/mod/openclaw.8_6.webp)

配對成功後，就可以跟你的龍蝦聊天了

![與龍蝦對話](/image/mod/openclaw.8_7.webp)
