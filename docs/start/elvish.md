---
url: /start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## 概述

Elvish 是使用 Go 開發的新型 shell，適合希望在命令列中進行復雜數據處理和交互操作的用户。x-cmd 工具集已引入 Elvish 以增強其功能和用户體驗。

## 安裝 x-cmd

::::ol
:::li 使用 curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li 使用 wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li 已安裝 x-cmd 的激活
如果已安裝 x-cmd，但在 Elvish 找不到相關命令：

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info 安裝時可能出現的錯誤
執行安裝命令時，可能會看到以下錯誤：

```sh
sh: Cannot set tty process group (No such process)
```

這是由於使用了 `sh -i` 並通過管道傳遞命令時，`sh -i` 無法獲取控制終端 (tty) 來進行交互。這是 shell 的正常行為，不會影響 x-cmd 的安裝和正常運行，可安全忽略。
:::

## `x elv --setup` 對 rc.elv 的改變

當用户使用 `x elv --setup` 時，執行以下操作：

1. 在 `$HOME/.config/elvish/lib` 增加兩個模組 [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) 和 [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv)
2. 在 `$HOME/.config/elvish/rc.elv` 中添加一行，啓動時啓用上述模組

### 激活代碼

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- 代碼注入操作由 [elv 模組代碼](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57) 執行
- 末尾有標識註釋 `# boot up x-cmd in Elvish.`
- 作用：引入增強函數，增加 PATH 路徑
- 策略：儘量不刪除 rc.elv 中的代碼，防止誤刪用户自定義配置

:::tip 配置建議
如果採用 x-cmd 安裝了工具（如 starship, asdf），需要在 `rc.elv` 進行配置，建議將配置代碼放置在 x-cmd 激活代碼**後面**。
:::

## FAQ

:::details 支持情況 {open}
1. **支持 pixi 的安裝及自動激活**

2. **以 @ 開頭的 alias 的支持情況**
   - 以 @ 開頭的 alias 主要用於 LLM 類模組（如 chat 模組的 @gpt, @gemini, writer 模組的 @zh, @en）
   - 由於 Elvish 不支持 @ 開頭的 alias，writer 模組中的 alias 改為 `a:en`, `a:zh` 提供
   - 考慮到已採用 `a:` 方式封裝模組，writer 直接激活所有語言 alias（其它 shell 根據系統語言選擇啓用）
   - 當前還無法通過 `x boot alias disable [chat|writer]` 禁用在 Elvish 啓動時引入的 alias

**注意**：上述支持仍處於 Beta 功能階段。
:::
