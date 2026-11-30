---
url: /mod/choco/cookbook-1.md
---

# x choco - 使用 Chocolatey 簡化 Windows 軟件包管理

##  簡介

`x choco` 模組是為 Windows 系統開發者和管理員設計的命令列工具，它利用強大的 Chocolatey 包管理器，簡化了 Windows 軟件的安裝、更新和卸載過程。  `x choco`  在 WSL2 或 Git Bash 等環境中運行，無需切換到 PowerShell，提高了工作效率。


## 主要功能

`x choco` 提供了以下核心功能：

::::ul

::: li **便捷的軟件包安裝**
使用 `install` 安裝包；支持 Chocolatey 源，也支持本地 `nuspec` / `nupkg`。

```bash
# 從 Chocolatey 源安裝軟件包
x choco install <package_name>

# 從本地 nuspec 文件安裝
x choco install <path/to/nuspec>

# 從本地 nupkg 文件安裝
x choco install <path/to/nupkg>
```
:::

::: li **高效的軟件包卸載**
使用 `uninstall` 卸載已安裝的包。

```bash
# 卸載單個軟件包
x choco uninstall <package_name>

# 卸載多個軟件包
x choco uninstall <package_name1> <package_name2> ...

# 卸載所有軟件包 (謹慎使用!)
x choco uninstall all
```
:::

::: li **代理配置**
`x choco proxy` 可配置 HTTP/HTTPS 代理，便於內網或跨境網絡環境使用。

```bash
# 配置代理 (示例)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **管理員權限運行**
部分操作需提升權限，可用 `x choco admin` 在管理員上下文中執行子命令。

```bash
# 以管理員權限安裝軟件包
x choco admin install <package_name>
```
:::

::: li **透傳原生 choco**
`x choco -- <choco_command>` 直接調用官方 `choco`，保留全部高級用法。

```bash
# 執行原生 choco search 命令
x choco -- search <keyword>
```
:::

::::


##  高級用法

###  配置文件

(此處可以補充關於配置文件的説明，例如如何配置默認源，以及如何管理多個配置文件以適應不同的環境。)


###  補全提示

`x choco` 提供了命令補全功能，方便用户快速輸入命令和參數。 (此處可以補充關於如何啓用補全提示的説明。)


##  示例

以下是一些 `x cht` 的使用示例：

::::ul

::: li 安裝 Git

```bash
x choco install git
```
:::

::: li 卸載 Node.js

```bash
x choco uninstall nodejs
```
:::

::: li 搜索包含 "python" 的軟件包

```bash
x choco -- search python
```
:::

::: li 以管理員權限更新 Chocolatey

```bash
x choco admin upgrade chocolatey
```
:::

::::


##  總結

`x choco` 模組通過簡化 Chocolatey 的使用，極大地提升了 Windows 系統軟件包管理的效率。  它易於使用，功能強大，是 Windows 開發者和系統管理員的理想工具。  請訪問 [https://x-cmd.com](https://x-cmd.com) 獲取更多信息。
