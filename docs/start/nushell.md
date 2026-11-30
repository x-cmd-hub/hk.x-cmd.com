---
url: /start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## 概述

Nushell 是由 Rust 驅動的 shell，提供現代風格的用户界面，並且支持強大的數據處理功能。x-cmd 工具集已引入 Nushell 以增強其功能和用户體驗。

## 安裝 x-cmd

::::ol
:::li 一鍵安裝
通過 curl 或 wget 下載並在 Nushell 中安裝 x-cmd：

```bash
curl https://get.x-cmd.com | sh
```

或

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li 已安裝 x-cmd 的激活
如果已安裝 x-cmd，但在 Nushell 找不到相關命令：

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## 主題定製

雖然 x-cmd [theme 模組](/mod/theme.md) 只支持 POSIX shell，但可以通過 x-cmd 輕鬆使用 ohmyposh 和 starship 主題：

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd 分別開發了 [starship 模組](/mod/starship.md) 和 [ohmyposh 模組](/mod/ohmyposh.md)，提供自動安裝配置、主題預覽等功能，統一的主題控制命令讓你輕鬆設置心儀的主題。

## `x nu --setup` 原理

當用户使用 `x nu --setup` 時，在 `$HOME/.config/nushell/env.nu` 中添加一行啓動代碼：

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

這一行的作用：
- 引入增強函數
- 增加 PATH 路徑
- 末尾有標識註釋 `# boot up x-cmd.`

:::tip 配置建議
如果採用 x-cmd 安裝了工具（如 starship, asdf），需要在 env.nu 進行激活或配置，建議在 x-cmd 激活代碼**後面**添加配置代碼。
:::

## FAQ

:::details 支持情況 {open}
1. **支持 pixi 的安裝及自動激活**

2. **以 @ 開頭的 alias 的支持情況**
   - 以 @ 開頭的 alias 主要用於 LLM 類模組（如 chat 模組的 @gpt, @gemini, @o，writer 模組的 @zh, @en）
   - 由於 Nushell 不支持 @ 開頭的 alias，writer 模組中的 alias 改為 `a:en`, `a:zh` 提供
   - 當前還無法通過 `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]` 禁用在 Nushell 啓動時引入的 alias

**注意**：上述支持仍處於 Beta 功能階段。
:::

:::details 當前問題 {open}
**pipe 問題**：嘗試對 x 命令進行函數包裝以獲取 Nushell 環境變量時，在 pipe 的處理和判斷方面會出現難以處理的問題。因此當前的 x 命令將關閉環境變量，轉而採用通過文件傳遞，以保證 pipe 可以正常使用。
:::
