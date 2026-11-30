---
url: /mod/sd.md
---
# x sd

sd（search & displace）是一種查找和替換文本工具，使用常見的正則表達式語法，類似於 sed，但專注於替換操作，從而使用起來更直觀、更易讀。

該模組主要通過 fzf 以交互方式預覽文本內容的更改，使用户能夠動態查看錶達式變更的效果，同時增加了免安裝直接使用的功能。

在 fzf 預覽窗口中，通過快捷鍵 `ctrl-s` 還可以使用 diff 來查看文本內容中的上下文差異。

## Examples

交互式查看錶達式查找和替換文本的效果

```sh
x sd <test.txt
```

結合 fzf 預覽對 test.txt 文件內容進行的修改

```sh
x sd --fzfapp test.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sd --fzfapp](/mod/sd/--fzfapp.md) | 使用 fzf 為 sd 提供交互式 APP |
| [x sd --cmd](/mod/sd/--cmd.md) | 直接運行 sd 命令 |
