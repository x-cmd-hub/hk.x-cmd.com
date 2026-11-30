---
url: /mod/starship.md
---
# x starship

starship 是一個適用於多種 Shell 的極簡、超快且無限可定製的命令列提示！

有關入門指南的詳細説明，請查看 https://starship.rs 上的文檔。



starship 模組是為 starship 設計的增強型模組，用户可以一鍵輕鬆切換主題。

該模組還包括一個主題預覽功能，允許用户直接在命令列中預覽不同的主題，簡化了選擇和更改主題的過程。


::: tip
當前模組 try/untry 功能僅適用於 bash 和 zsh 環境
:::

::: tip
使用 starship 模組的主題將覆蓋當前環境的 STARSHIP_CONFIG 變量
:::


## Examples

調用 `x starship fz` 命令，交互式預覽 starship 主題

```sh
x starship
```

全局使用 'gruvbox-rainbow' 主題

```sh
x starship use gruvbox-rainbow
```

全局使用自定義配置主題

```sh
x starship use path/to/custom.toml
```

取消全局使用的主題

```sh
x starship unuse
```

在當前會話嘗試使用 'pastel-powerline' 主題

```sh
x starship try pastel-powerline
```

查看當前使用的主題配置

```sh
x starship current
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x starship ls](/mod/starship/ls.md) | 羅列所有主題 |
| [x starship fz](/mod/starship/fz.md) | 交互式羅列所有主題的預覽效果 |
| [x starship which](/mod/starship/which.md) | 獲取指定主題的配置文件路徑 |
| [x starship update](/mod/starship/update.md) | 更新所有主題配置和預覽文件 |
| [x starship use](/mod/starship/use.md) | 全局使用指定的主題 |
| [x starship unuse](/mod/starship/unuse.md) | 取消全局使用的主題 |
| [x starship try](/mod/starship/try.md) | 在當前會話嘗試使用指定主題 |
| [x starship untry](/mod/starship/untry.md) | 取消當前會話嘗試使用的主題 |
| [x starship current](/mod/starship/current.md) | 顯示當前使用的提示主題 |
| [x starship feature](/mod/starship/feature.md) | 管理當前主題的 feature 功能 |
| [x starship --](/mod/starship/--.md) | 使用 starship 原生命令 |
