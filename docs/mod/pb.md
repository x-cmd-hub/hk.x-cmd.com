---
url: /mod/pb.md
---
# x pb

通用命令列剪貼板工具。支持 macOS (pbcopy/pbpaste)、

Windows (clip/powershell)、Linux (xclip/xsel/wl-copy) 和 Termux。

自動檢測平台，SSH 會話中使用 OSC52 協議。


::: tip
支持的複製方式：macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## Examples

管道內容複製到剪貼板（默認 copy）

```sh
echo "hello" | x pb
```

複製參數文本到剪貼板

```sh
x pb c hello world
```

粘貼剪貼板內容

```sh
x pb p
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pb c](/mod/pb/c.md) | 將命令列輸出內容複製到剪貼板中 |
| [x pb p](/mod/pb/p.md) | 將剪貼板中的內容粘貼到命令列 |
