---
url: /start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## 概述

fish（Friendly Interactive Shell）是一個友好易用的智能命令列 shell。x-cmd 工具集已融入 fish，為你的命令列之旅增添更多樂趣和效率。

## 安裝 x-cmd

::::ol
:::li 一鍵安裝
通過 curl 或 wget 安裝：

```bash
curl https://get.x-cmd.com | sh
```

或

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li 啓動時自動加載
設置 fish 配置文件，啓動時自動加載 x-cmd：

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

如果當前 shell 已安裝 x 命令（如 bash），可直接使用：

```bash
x fish --setup
```
:::
::::

:::info 小貼士
- 沒有安裝 fish？`x fish` 會幫你下載並啓動最新穩定版
- `x fish` 優先使用系統已安裝的 fish，沒有則自動下載
:::

## 主題定製

雖然 x-cmd [theme 模組](/mod/theme.md) 只支持 POSIX shell，但可以通過 x-cmd 使用 ohmyposh 和 starship 主題：

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd 分別開發了 [starship 模組](/mod/starship.md) 和 [ohmyposh 模組](/mod/ohmyposh.md)，提供自動安裝配置、主題預覽等功能。

:::info 重要提示
- 設置主題後，fish 啓動加載 x-cmd 時會自動加載主題，無需手動修改配置文件
- ohmyposh 對 fish 3.3 以下版本支持較差，建議升級到 3.3 或更高版本，或選擇 starship
:::

## 智能補全

啓動 x-cmd 後，fish 的命令補全功能將自動激活。

## `x fish --setup` 原理

fish 默認加載 `$HOME/.config/fish/config.fish` 文件。`x fish --setup` 在該文件開頭添加：

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

同時初始化 `$HOME/.x-cmd.root/local/data/fish/rc.fish` 文件，源碼可在 [x-cmd 倉庫](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish) 查看。

## `x fish`：運行 fish 腳本

即使沒有預裝 fish，也可使用 `x fish` 下載並運行 fish 腳本：

```bash
x fish                  # 交互式 fish shell

x hi.fish               # 運行當前目錄下的 hi.fish 腳本
x fish hi.fish          # 等價命令

x ljh:hi.fish           # 運行 x-cmd hub 上 ljh 作者共享的腳本
x fish ljh:hi.fish      # 等價命令
```

更多關於 [x-cmd hub 服務](https://hub.x-cmd.com) 的信息，請參考 [hub 模組文檔](/mod/hub.md)。

## 在 fish 腳本中使用 x-cmd

### x-cmd 已安裝

如果環境已安裝 x-cmd，直接使用 `x fish` 運行腳本：

```fish
# v0.5.10 及以上版本支持
source $HOME/.x-cmd.root/boot/rc.fish

# 現在可以在腳本中使用 x 命令
```

**注意：**
- 與其他 shell 不同，fish 在執行腳本（非交互模式）時默認會加載 `config.fish`
- 可使用 `--no-config` 或 `-N` 參數禁止加載

### 按需安裝 x-cmd

在 fish 腳本中按需安裝 x-cmd（確保環境已安裝 curl 或 wget）：

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# v0.5.10 及以上版本支持
source $HOME/.x-cmd.root/boot/rc.fish
# 現在可以在腳本中使用 x 命令
```

如有問題，歡迎到 [x-cmd 源碼倉庫](https://github.com/x-cmd/x-cmd) [反饋](/start/community.md)。
