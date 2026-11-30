---
url: /start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## 概述

tcsh 是具有可編程命令列 completion、命令列編輯等功能的 C shell。x-cmd 工具集已引入 tcsh 以增強其功能和用户體驗。

## 安裝 x-cmd

::::ol
:::li 使用 curl
通過 curl 下載並在 tcsh 中安裝 x-cmd：

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li 使用 wget
通過 wget 下載並在 tcsh 中安裝 x-cmd：

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li 已安裝 x-cmd 的激活
如果已安裝 x-cmd，但在 tcsh 找不到相關命令，請運行以下命令進行激活：

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## FAQ

:::details 支持情況 {open}
**支持的系統/環境：** Linux、MacOS、WSL、Cygwin、MSYS2（如 Gitbash）

**x-cmd 提供的工具：**
- [常用命令封裝](/mod/zuz.md)：cd、ip、ps、tar、apt、brew 等，比原生命令更智能
- [輕量包管理工具](/pkg/.md)：使用 shell 和 awk 實現，可快速獲取常用軟件
- [實用網站 CLI](/mod/cht.md)：github.com、cht.sh 等 API 封裝
- [AI 工具](/mod/openai.md)：ChatGpt/Gemini/Jina.ai 等的 CLI

**注意**：上述支持仍處於 Beta 功能階段。
:::
