---
url: /mod/scoop/cookbook-1.md
---

# x scoop - 增強 Scoop 用户體驗

## 介紹

`x scoop` 是一個基於 Scoop 的增強型 Windows 包管理工具。Scoop 本身是一個功能強大的包管理器，類似於 Linux 上的 apt 或 yum，但 `x scoop` 在其基礎上進行了改進，使其更加易用和高效。

## 主要特點

::::ul
:::li 自動下載
`x scoop` 簡化了 Scoop 的安裝、更新和卸載流程，無需在不同的終端之間切換
:::

:::li 效率提升
集成了 `scoop-search`，顯著提升了軟件搜索速度，極大改善用户體驗
:::

:::li 鏡像設置
一鍵設置國內鏡像 (例如 Gitee)，加速下載速度，尤其適用於中國大陸用户
:::

:::li 強大的補全功能
提供了智能的命令補全，方便用户快速輸入命令
:::

:::li 代理支持
方便地配置和使用網絡代理，突破網絡限制
:::

:::li 多功能擴展
提供了豐富的子命令，例如 `x scoop qs` (快速搜索)、`x scoop ls` (列出已安裝應用)、`x scoop config` (配置管理) 等
:::

:::li DuckDuckGo 搜索集成
方便地使用 DuckDuckGo 搜索 Scoop 相關的資料
:::

:::li AI 輔助搜索
結合 AI 模組，對搜索結果進行總結和篩選，提供更精準的信息
:::
::::

## 快速上手

### 安裝

首先，你需要安裝 Scoop。  具體的安裝方法請參考 Scoop 的官方文檔。安裝完成後，你就可以開始使用 `x scoop` 了。

### 基本用法

以下是一些常用的 `x scoop` 命令：

::::ul
:::li 安裝軟件
`x scoop install <軟件名>` 例如：`x scoop install 7zip`
:::

:::li 更新軟件
`x scoop update <軟件名>` 或者 `x scoop update` 更新所有軟件
:::

:::li 卸載軟件
`x scoop uninstall <軟件名>`
:::

:::li 列出已安裝軟件
`x scoop ls` 或 `x scoop list`
:::

:::li 搜索軟件
`x scoop search <關鍵詞>` 或使用更快的 `x scoop qs <關鍵詞>`
:::

:::li 查看軟件信息
`x scoop info <軟件名>`
:::

:::li 列出所有可安裝軟件
`x scoop la`
:::

:::li 管理鏡像
`x scoop mirror set gitee` (設置 Gitee 鏡像)
:::

:::li 配置代理
`x scoop config proxy http://your_proxy:port`
:::

:::li 啓用/禁用 aria2
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li 使用 DuckDuckGo 搜索
`x scoop : <關鍵詞>` (例如: `x scoop : 7zip`)
:::

:::li 使用 AI 輔助搜索
`x scoop :: <關鍵詞>` (例如: `x scoop :: bucket`)
:::
::::

### 高級用法

#### 使用配置文件

`x scoop` 支持配置文件，你可以通過 `x scoop config` 命令來管理配置，例如設置代理、鏡像等。

#### 使用不同的 Bucket

Scoop 支持多個 Bucket (軟件源)，你可以通過 `x scoop bucket add <bucket>` 添加新的 Bucket，然後從新的 Bucket 中安裝軟件。例如：`x scoop bucket add extras`

#### 執行原生 Scoop 命令

如果你需要執行 Scoop 的原生命令，可以使用 `x scoop -- <scoop 命令>`。例如：`x scoop -- bucket list`

## 示例

::::ul
:::li 使用 Gitee 鏡像安裝 7zip
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li 使用代理安裝軟件
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li 快速搜索 VSCode
```bash
x scoop qs vscode
```
:::

:::li 使用 DuckDuckGo 搜索 Scoop buckets
```bash
x scoop : bucket
```
:::

:::li 使用 AI 總結 Scoop buckets 信息
```bash
x scoop :: bucket
```
:::
::::

## 總結

`x scoop`  極大地簡化了 Scoop 的使用，並提供了許多額外的功能，提高了效率和用户體驗。  無論是新手還是老手，都能從中受益。  更多信息，請訪問 [x-cmd 官網](https://x-cmd.com)。
