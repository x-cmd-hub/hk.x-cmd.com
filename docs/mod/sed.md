---
url: /mod/sed.md
---
# x sed

sed（Stream Editor）是一個強大的文本處理工具，支持以流的方式處理大量文本，適用於文件內容的搜索、替換、插入和刪除等操作。

該模組主要通過 fzf 以交互方式預覽文本內容的更改，使用户能夠動態查看錶達式變更的效果。

在 fzf 預覽窗口中，通過快捷鍵 `ctrl-s` 還可以使用 diff 來查看文本內容中的上下文差異。

## Examples

Example: 交互式查看錶達式查找和替換文本的效果

```sh
x sed <test.txt
```

Example: 結合 fzf 預覽對 test.txt 文件內容的修改

```sh
x sed --fzfapp test.txt
```

Example: 將 'world' 替換為 'universe'

```sh
echo "hello world" | x sed 's/world/universe/'
```

Example: 全局替換文件中所有 'foo' 為 'bar'

```sh
x sed 's/foo/bar/g' file.txt
```

Example: 打印文件的第 2 到 5 行

```sh
x sed -n '2,5p' file.txt
```

Example: 刪除包含 pattern 的行

```sh
x sed '/pattern/d' file.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sed --fzfapp](/mod/sed/--fzfapp.md) | 使用 fzf 為 sed 提供交互式 APP |
| [x sed --cmd](/mod/sed/--cmd.md) | 直接運行 sed 命令 |
