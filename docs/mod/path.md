---
url: /mod/path.md
---
# x path

命令列處理 PATH 變量，支持添加、刪除、去重等操作

## Examples

示例: 使用交互式 app 查看 PATH 變量中引入的文件目錄

```sh
x path
```

示例: 在 PATH 變量的最前面添加 /usr/bin 目錄

```sh
x path unshift /usr/bin
```

示例: 在 PATH 變量的最後面添加目錄

```sh
x path push /usr/local/bin
```

示例: 移除 PATH 變量中重複的文件目錄

```sh
x path uniq
```

示例: 移除 PATH 變量引入 /bin 目錄

```sh
x path rm /bin
```

示例: 移除 PATH 變量中最後面的文件目錄

```sh
x path pop
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x path ls](/mod/path/ls.md) | 列出 PATH 變量引入的文件目錄 |
| [x path unshift](/mod/path/unshift.md) | 在 PATH 變量的最前面添加新文件目錄 |
| [x path push](/mod/path/push.md) | 在 PATH 變量的最後面添加新文件目錄 |
| [x path uniq](/mod/path/uniq.md) | 移除 PATH 變量中重複的文件目錄 |
| [x path pop](/mod/path/pop.md) | 移除 PATH 變量中最後面的文件目錄 |
| [x path rm](/mod/path/rm.md) | 移除 PATH 變量引入的文件目錄 |
