---
url: /mod/neo.md
---
# x neo

Neofetch 是 screenfetch 的更新版本，其中 neo 意為 "new"。

X-CMD 將其理解為《黑客帝國》中的 Neo。提供的默認子命令

"fetch" 能夠實現類似 neofetch 的功能。



從長遠來説，neo 將發展成一個根據系統信息協助用户管理和

理解操作系統的 AI 智能體。後面我們將提供 "x neo chat"

以實現交互式的系統協助。



目前，它顯示操作系統、內核、運行時間、軟件包、Shell、

桌面環境、窗口管理器、CPU、GPU、內存等系統信息，

並配以發行版 ASCII 藝術 Logo。支持標準和大尺寸 ASCII 藝術 Logo、

多種顯示模式（mini/std/all/llm/ui）以及可定製的信息組件。


::: tip 使用 'x neo logo ls' 查看所有支持的發行版 Logo
使用 'x neo logo large &lt;name&gt;' 顯示大尺寸 Logo

使用 'x neo --cfg' 配置啓動行為
:::


## Examples

使用默認設置顯示系統信息

```sh
x neo
```

顯示所有可用的系統信息

```sh
x neo fetch --all
```

列出所有支持的發行版 Logo

```sh
x neo logo ls
```

打印 Arch Linux ASCII 藝術 Logo

```sh
x neo logo print arch
```

打印大尺寸 Arch Linux Logo

```sh
x neo logo large arch
```

顯示精簡的系統信息

```sh
x neo fetch --mini
```

不顯示 Logo，僅展示系統信息

```sh
x neo fetch --no-logo
```

配置啓動行為

```sh
x neo --cfg
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x neo fetch](/mod/neo/fetch.md) | 顯示系統信息（默認命令） |
| [x neo logo](/mod/neo/logo.md) | Logo 操作 - 打印 ASCII 藝術 Logo |
| [x neo update](/mod/neo/update.md) | 更新 neo 模組 |
| [x neo boot](/mod/neo/boot.md) | 啓動操作，用於開機顯示 |
| [x neo fastfetch](/mod/neo/fastfetch.md) | 運行 fastfetch 命令 |
| [x neo --cfg](/mod/neo/--cfg.md) | 配置 neo 設置（啓動、tmux、ssh 模式） |
