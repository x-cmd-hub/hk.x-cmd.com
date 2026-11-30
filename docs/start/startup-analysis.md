---
url: /start/startup-analysis.md
---

# 啓動分析

## 加載流程

x-cmd 安裝在 `$HOME/.x-cmd.root/` 目錄。

::::ol
:::li Shell 配置文件加載
交互式 bash 加載 `$HOME/.bash_profile` 或 `$HOME/.bashrc`，包含：
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # boot up x-cmd.
```
:::

:::li X 啓動文件
`$HOME/.x-cmd.root/X` 設置版本並定位代碼目錄：
- 設置默認版本 `___X_CMD_VERSION_DEFAULT=latest`
- 根據版本設置 `___X_CMD_ROOT` 指向具體安裝目錄
:::

:::li 版本目錄結構
- latest、alpha、beta、v1 等指向八位十六進制版本號目錄
- 源碼文件夾中的 X 文件加載 xrc 模組
- 十六進制版本號由核心代碼生成，精確描述版本
:::
::::

## xrc 模組

xrc 模組負責實際功能加載：

::::ul
:::li 基礎加載
加載必要的函數和代碼
:::

:::li 配置加載
加載用户的配置文件
:::

:::li 交互環境初始化
- 加載命令補全功能
- 配置 alias
- 加載並配置主題模組
:::
::::
