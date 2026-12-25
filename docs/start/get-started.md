---
url: /start/get-started.md
---

# 入門指南 🚀

歡迎使用 **X-CMD**！
X-CMD 是一款小巧而強大的 **命令列工具集**：

::::ul
:::li 🧩 內置模組
**100+ x-cmd 功能模組**，覆蓋文件管理、網絡工具、開發輔助等場景
:::
:::li 📦 包管理器
自帶 **500+ 工具** 的包管理器，無需 root 即可使用
:::
:::li ☁️ AI 支持
集成 **雲服務與 AI 模組**，一鍵調用大語言模型
:::
::::

## 三步快速上手

:::::ol
::::li 第一步 · 安裝 X-CMD

在終端運行以下命令：

```sh
eval "$(curl https://get.x-cmd.com)"
```

安裝過程會自動完成：
- ✅ 下載安裝到 `~/.x-cmd.root`
- ✅ 創建必要目錄
- ✅ 更新 `rc 文件`（如 `~/.bashrc`），加載 `x` 命令

:::tip 安裝完成後
直接運行 `x` 命令即可使用，例如：
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 更多安裝方式請看 [安裝指南](/start/.md)、[x-install 入門指南](/install/get-started.md)
::::

::::li 第二步 · 自動補全

X-CMD 默認自帶自動補全功能：
- 按 <kbd>Tab</kbd> 即可補全命令和選項
- 自動適配中/英文提示
- 資源包隨 X-CMD 更新

手動更新補全資源：

```sh
x advise man update
```
::::

::::li 第三步 · 玩轉命令列

**🎨 美化終端** 試試 130+ 個提示符主題：

```sh
x theme use dracula
```

**🌐 測試網絡** 更直觀的 `ping` 輸出：

```sh
x ping bing.com
```

**📦 安裝工具** 無需 root，直接安裝 Python：

```sh
x pkg use python
```

**🤖 使用 AI** 調用 Gemini / OpenAI / DeepSeek / Grok / Ollama 等大語言模型：

```sh
# 交互式初始化配置
x chat --init

# 向大語言模型發送請求
@ "如何在 Docker 中設置持久化 MySQL？"
```
::::
:::::

## 更新與卸載

::::ul
:::li 更新 X-CMD
```sh
x upgrade
```
:::
:::li 卸載 X-CMD
```sh
x uninstall self
```
:::
::::

## 下一步

💡 **探索更多**：

::::ul
:::li [模組搜索](/mod/.md)
瀏覽 100+ 功能模組，像積木一樣組合使用
:::
:::li [x-cmd 包搜索](/pkg/.md)
發現 500+ 安全驗證的二進制工具
:::
:::li [安裝命令搜索](/install/.md)
系統包管理器和第三方工具的安裝方法合集
:::
::::

## FAQ

:::details 與 Carapace 的衝突 {open}

**衝突描述**：`carapace` 內置的 `x` 命令補全會覆蓋 `x-cmd` 自身的補全。

**解決方案**：在 `~/.zshrc`、`~/.bashrc` 或 `elvish.rc` 中，確保 `x-cmd` 的加載順序晚於 `carapace`。

更多信息：`x advise addon -h` 和 `x advise autoload -h`
:::

:::details 與 Zinit 插件的衝突 {open}
**衝突描述**：Zinit 包含一個名為 `x` 的插件，用於文件解壓，與 `x-cmd` 衝突。

**解決方案**：
1. 禁用 Zinit 的 `x` 插件
2. 對 Zinit 的 `x` 插件進行重命名
3. 在 `~/.zshrc` 中，確保 `x-cmd` 在 `zinit` 之後加載

**未來計劃**：我們正在探索允許用户自定義 `x-cmd` 的別名，但工作量較大，需要較長時間。
:::

:::details 與 X.org/Xquartz 的 `X` 命令衝突 {open}
**衝突描述**：在 macOS 等大小寫不敏感文件系統中，`X.org/Xquartz` 的 `X` 命令可通過小寫 `x` 調用，可能與 `x-cmd` 衝突。

**影響評估**：通常影響不大。`x-cmd` 的可執行文件命名為 `x-cmd`，未加載 x-cmd 環境時調用 `X` 會指向 `X.org`。只有當用户在腳本中明確使用小寫 `x` 且 x-cmd 環境已加載時，才可能意外調用 x-cmd。

**解決方案**：在腳本中使用更明確的 `Xquartz` 命令。（`X` 實際上是 `Xquartz` 的軟鏈接。）
:::
