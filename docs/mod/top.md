---
url: /mod/top.md
---
# x top

使用增強的交互式 UI 顯示實時進程信息。

當可用時自動使用 bottom (btm) 以獲得更好的可視化效果。

在非 TTY 環境中回退到系統 top 命令。


::: tip 交互模式下會自動下載 bottom，若想卸載可以使用 'x env gc bottom' 命令。
關於 bottom，請訪問 https://x-cmd.com/pkg/bottom
:::


## Examples

示例: 使用 bottom 啓動交互式進程查看器

```sh
x top
```

示例: 顯式啓動 bottom 進程查看器

```sh
x top btm
```

示例: 直接運行系統 top 命令

```sh
x top --
```

示例: 以基礎模式啓動 bottom

```sh
x top btm --basic
```

示例: 檢測輸出是否被管道傳輸，回退到系統 top

```sh
echo test | x top
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x top btm](/mod/top/btm.md) | 啓動 bottom 進程查看器 |
| [x top --](/mod/top/--.md) | 直接運行系統 top 命令 |
