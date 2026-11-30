---
url: /mod/codex/cookbook-3.md
---

# `x codex` 如何接入第三方模型

默認情況下，Codex 使用 OpenAI 的 ChatGPT 系列模型。對於國內用户，訪問 ChatGPT 可能遇到網絡或賬號限制。`x codex` 模組提供了 `zhipu`、`kimi`、`siliconflow` 等子命令，讓你把 Codex 切換到智譜、Kimi、SiliconFlow 等第三方國內模型，無需 VPN 或海外賬號即可獲得更快的響應與更穩定的訪問。

下面分別説明各廠商的接入方式。

## 接入智譜 AI

智譜 AI 是國內領先的大模型提供商之一，GLM 系列模型（如 GLM-5.3）在代碼生成、知識問答等任務上表現穩定。

### 獲取智譜 API Key

::::ol
:::li 註冊並登錄智譜 AI 開放平台
訪問[智譜 AI 開放平台](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) 創建賬號。
:::

:::li 創建 API Key
在 “API Keys” 頁面生成新密鑰。建議為不同項目創建不同 Key，方便管理與追蹤用量。
:::
::::

### 啓動 Codex 並接入智譜

配置好 Key 後，用 x-cmd 提供的快捷命令啓動即可。

::::ol
:::li 通過 x-cmd 配置智譜
```bash
x zhipu init
# 或手動設置：x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li 啓動 Codex
```bash
x codex zhipu
```
:::
::::

也可以直接通過環境變量啓動：

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## 接入 MiniMax

### 獲取 MiniMax API Key

::::ol
:::li 訪問 MiniMax 控制台
訪問 [MiniMax 控制台](https://platform.minimaxi.com/user-center/basic-information/interface-key) 創建賬號。
:::

:::li 創建 API Key
在賬户設置中生成新密鑰。
:::
::::

### 啓動 Codex 並接入 MiniMax-M3

配置好 Key 後，用 x-cmd 提供的快捷命令啓動即可。

::::ol
:::li 通過 x-cmd 配置 MiniMax
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li 啓動 Codex
```bash
x codex minimax
```
:::
::::

也可以直接通過環境變量啓動：

```bash
export MINIMAX_API_KEY=”<your_siliconflow_api_key>”
x codex minimax
```

配置完成後，Codex 將使用對應廠商的模型處理編程請求，交互方式與原生 ChatGPT 模型幾乎一致，無需學習新的命令列操作。
