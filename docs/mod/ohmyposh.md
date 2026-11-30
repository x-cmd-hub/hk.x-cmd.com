---
url: /mod/ohmyposh.md
---
# x ohmyposh

oh-my-posh 是一個跨平台工具，用於渲染你的提示符。

它可以在任何地方使用相同的配置，提供一致的體驗，無論你在哪裏。

有關入門指南的詳細説明，請查看 https://ohmyposh.dev 上的文檔。



ohmyposh 模組是一個為 oh-my-posh 設計的增強模組，幫助用户下載主題資源包，使主題更改變得更加容易。

該模組還包括一個主題預覽功能，允許用户在命令列中直接預覽不同主題，簡化了主題選擇和更換的過程。


::: tip
當前模組 try/untry 功能僅適用於 bash 和 zsh 環境
:::

::: tip
使用 ohmyposh 模組的主題將覆蓋當前環境的 POSH_THEME 變量
:::

::: tip
1_shell 主題不兼容 xonsh，詳情請查看 github.com/JanDeDobbeleer/oh-my-posh/issues/6282
:::


## Examples

調用 `x ohmyposh fz` 命令，交互式預覽 oh-my-posh 主題

```sh
x ohmyposh
```

全局使用 montys 主題

```sh
x ohmyposh use montys
```

全局使用自定義配置主題

```sh
x ohmyposh use <custom file path>
```

取消全局使用的主題

```sh
x ohmyposh unuse
```

在當前會話嘗試使用 agnoster 主題

```sh
x ohmyposh try agnoster
```

查看當前使用的主題配置

```sh
x ohmyposh current
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ohmyposh ls](/mod/ohmyposh/ls.md) | 羅列所有主題 |
| [x ohmyposh fz](/mod/ohmyposh/fz.md) | 交互式羅列所有主題的預覽效果 |
| [x ohmyposh which](/mod/ohmyposh/which.md) | 獲取指定主題的配置文件路徑 |
| [x ohmyposh update](/mod/ohmyposh/update.md) | 更新所有主題配置和預覽文件 |
| [x ohmyposh use](/mod/ohmyposh/use.md) | 全局使用指定的主題 |
| [x ohmyposh unuse](/mod/ohmyposh/unuse.md) | 取消全局使用的主題 |
| [x ohmyposh try](/mod/ohmyposh/try.md) | 在當前會話嘗試使用指定主題 |
| [x ohmyposh untry](/mod/ohmyposh/untry.md) | 取消當前會話嘗試使用的主題 |
| [x ohmyposh current](/mod/ohmyposh/current.md) | 顯示當前使用的提示主題 |
| [x ohmyposh feature](/mod/ohmyposh/feature.md) | 管理當前主題的 feature 功能 |
| [x ohmyposh --](/mod/ohmyposh/--.md) | 使用 oh-my-posh 原生命令 |
