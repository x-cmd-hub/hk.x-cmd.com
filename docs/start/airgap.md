---
url: /start/airgap.md
---

# 內網離線安裝

在沒有外網訪問的環境中安裝 x-cmd，有兩種方式：

- **方案一**：SSH 一鍵部署（外網機器已安裝 x-cmd）
- **方案二**：安裝包手動安裝（外網未安裝 x-cmd）

## 方案一：SSH 一鍵部署

如果你已經在使用 x-cmd，這是最快捷的方式。

::::ol
:::li 執行部署命令
從外網機器推送到內網目標機器：

```bash
x ssh setup user@hostname
```

命令會自動完成：打包 x-cmd 代碼 → 通過 SSH/SCP 上傳 → 執行安裝 → 配置啓動加載。
:::

:::li 驗證安裝
SSH 登錄目標機器檢查：

```bash
ssh user@hostname
x version
```
:::
::::

:::tip 前提條件
- 外網機器已安裝 x-cmd
- 能通過 SSH 登錄目標機器
- 傳輸的是代碼包，**不包含**外網機器的自定義配置
:::

## 方案二：安裝包手動安裝

如果你還沒有安裝 x-cmd，或者無法 SSH 訪問內網機器，可通過安裝包部署。

::::ol
:::li 下載、傳輸並安裝
在外網機器下載安裝包，傳輸到內網後解壓安裝：

```bash
# 1. 在外網機器下載
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. 將 latest.tgz 傳輸到內網機器，然後解壓安裝
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li 驗證安裝
重新加載 shell 配置：

```bash
source ~/.bashrc
x version
```
:::
::::

## 方案對比

| 維度 | 方案一：SSH 一鍵部署 | 方案二：安裝包手動安裝 |
|------|---------------------|----------------------|
| 前提 | 外網機器**已安裝** x-cmd | 外網機器**無需** x-cmd |
| 網絡 | 需 SSH 通道 | 完全離線 |
| 步驟 | 一條命令 | 下載 → 傳輸 → 解壓 → 安裝 |
| 場景 | 可 SSH 訪問的內網環境 | 完全隔離的空氣牆環境 |

## 安裝後的本地功能

內網環境中，以下功能完全可用：

::::ul
:::li Shell 體驗增強
[theme](/mod/theme.md) 主題定製、智能 Tab 補全、語法高亮、歷史記錄增強、目錄快速跳轉
:::

:::li 文件與系統工具
文件列表增強（[ls](/mod/ls.md)）、路徑操作（[path](/mod/path.md)）、進程查看（[ps](/mod/ps.md)）、磁盤使用（[df](/mod/df.md)）
:::

:::li 開發輔助
Git 增強（[git](/mod/git.md)）、Git 配置管理（[gitconfig](/mod/gitconfig.md)）、Git 鈎子管理（[githook](/mod/githook.md)）、Docker 快捷操作（[docker](/mod/docker.md)）
:::

:::li AI 與本地大模型
本地 LLM 框架支持（[llmf](/mod/llmf.md)）——調用本地部署的開源模型
:::
::::

:::warning 受限功能
以下功能需要聯網：
- 軟件包安裝（[env](/mod/env.md)、[install](/mod/install.md)）
:::

## 進一步閲讀

- [模組上手指南](/mod/get-started.md) — 瞭解 x-cmd 模組系統
- [主題模組文檔](/mod/theme.md) — 配置終端外觀
- [LLMF 模組文檔](/mod/llmf.md) — 本地 LLM 框架支持
