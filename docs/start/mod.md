---
url: /start/mod.md
---

# X-CMD 中的模組

X-CMD 的每項功能以<u>模組為單位</u>進行 shell/awk 代碼封裝：

- 除核心模組外，其他模組**按需加載**
- 優先使用 POSIX Shell 代碼實現，保持輕量級
- 需要性能的功能，使用開源二進制項目的 shell 層封裝

通過 `x <模組名>` 直接使用模組，常用模組還提供函數直接調用方式。

::::ul
:::li 壓縮與解壓：zuz 模組
- `x z` 調用 `x zuz z`，按後綴名壓縮文件
- `x uz` 解壓任何格式壓縮包
- [=> zuz 文檔](/mod/zuz.md)
:::

:::li cd 增強：cd 模組
- 類似 autojump 和 z 的增強版 cd
- `cd` 即調用 `x cd`，提供自由的文件夾跳轉
- 設置別名：`alias c='x cd'`
- [=> cd 文檔](/mod/cd.md)
:::

:::li 主題切換：theme 模組
`x theme` 選擇主題，支持 bash/zsh/dash/ash
- [theme 模組文檔](/mod/theme.md)
- [theme 上手指南](/theme/.md)
:::

:::li 環境管理：env 模組
nvm + pyenv + sdkman + direnv，功能與 asdf 類似，底層實現不同
- [env 模組文檔](/mod/env.md)
:::

:::li 工作區管理：ws 模組
提供工作區<sup>workspace</sup>環境管理，支持定製環境變量和專用腳本模組
- [ws 模組文檔](/mod/ws.md)
:::
::::

## 核心模組 env 和 pkg

x-cmd 提供多版本工具鏈的下載、使用、管理功能：

- **env**：實現環境管理功能
- **pkg**：面向用户的友好封裝模組

x-cmd 不是全面的包管理工具，核心目標：

1. 提供開發運行時，支持腳本快速無感部署（不需 sudo，不需人工安裝）
2. 提供常用工具，一般不需要 sudo 權限
3. 工具儘可能跨平台，便於編寫跨平台腳本

- [env](/mod/env.md) 模組文檔
- [pkg 列表](/pkg/.md)

## 軟件使用模式

::::ol
:::li 臨時使用
`x <軟件名稱>` 按需下載並直接執行，**非安裝模式**
- 軟件只能通過 `x <軟件名稱>` 調用
- 快捷，不污染用户環境
:::

:::li 當前環境安裝
`x env try jq` 在當前環境安裝 jq
- 可用 `jq` 直接調用
- 修改當前 shell 環境變量，不影響其他 shell
:::

:::li 全局安裝
`x env use jq` 全局安裝
- 二進制加入 x-cmd 的 bin 目錄
- 自動添加到 `$PATH`，所有 shell 可用
:::
::::

::: warning 環境變量例外
少數軟件安裝後還需額外環境變量，如早期 Java 需 `JAVA_HOME`。

- 僅當前 shell 及新啓動 shell 加載環境變量
- 其他 shell 需重啓或使用 `x env boot java`
:::

## 更多模組

[=> 模組列表](/mod/.md) 包含常用穩定的模組。未列出的模組也可用，但文檔待完善，功能可能調整。

## FAQ

:::details 正在開發的模組何時發佈？ {open}

當前開發中的模組約 200 個，因精力有限，僅發佈必需模組。
:::

:::details 如何支持 x-cmd 的工作？ {open}

- [x-cmd hub](https://hub.x-cmd.com) / [hub 上手指南](/start/hub.md)
- [x-cmd 贊助商計劃](/support.md)
:::
