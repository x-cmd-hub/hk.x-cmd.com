---
url: /start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## 概述

xonsh 是由 Python 驅動的 shell，支持在命令列中混合使用 Python 和 shell 命令。x-cmd 工具集已引入 xonsh 以增強其功能和用户體驗。

## 安裝 x-cmd

::::ol
:::li 使用 curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li 使用 wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li 已安裝 x-cmd 的激活
如果已安裝 x-cmd，但在 xonsh 找不到相關命令：

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## `x onsh --setup` 對 .xonshrc 的改變

當用户使用 `x onsh --setup` 時，在 `$HOME/.xonshrc` 中添加一行啓動代碼，以在啓動 xonsh 時啓用 [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) 模組。

### 激活代碼

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- 末尾有標識註釋 `# boot up x-cmd.`
- 作用：引入增強函數，增加 PATH 路徑
- 策略：儘量不刪除 .xonshrc 中的代碼，防止用户自定義配置丟失

:::tip 配置建議
如果採用 x-cmd 安裝了工具（如 starship, asdf），需要在 .xonshrc 進行激活或配置，建議在 x-cmd 激活代碼**後面**添加配置代碼。
:::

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

:::details 當前問題 {open}
1. **@命令調用問題**

   在 xonsh 裏，`@<name>` 會被解釋為 annotation。不提供參數時（如 `@gemini`），xonsh 會等待用户傳入被裝飾的函數。可輸入 `;` 來避免，如 `@gemini ;`。

2. **pipe 問題**

   嘗試對 x 命令進行函數包裝以獲取 xonsh 環境變量時，在 pipe 的處理和判斷方面會出現難以處理的問題。因此當前的 x 命令將關閉環境變量，轉而採用通過文件傳遞，以保證 pipe 可以正常使用。
:::
