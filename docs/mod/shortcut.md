---
url: /mod/shortcut.md
---
# x shortcut

一次配置，永久生效。支持 ash、bash、csh、dash、elvish、fish、nu、xonsh 等主流 Shell。

設置短名替代長命令，如 `xd` 替代 `x docker`，`ll` 替代 `ls -lah`。


::: tip
- 短名存儲在 YAML 配置文件中，編譯生成各 Shell 專用代碼
- 使用 `x shortcut set --x-cmd <cmd>` 創建 x-cmd 集成的短名
- 使用 `x shortcut compile <shell>` 編譯生成對應 Shell 的別名代碼
- 使用 `x shortcut ls` 查看所有短名
:::


## Examples

設置 xd 短名指向 x docker

```sh
x shortcut set --x-cmd docker xd
```

設置 ll 短名指向 ls -lah

```sh
x shortcut set --cmd 'ls -lah' ll
```

列出所有短名

```sh
x shortcut ls
```

以人類可讀格式查看配置

```sh
x shortcut get --format human <name>
```

刪除 mac 短名

```sh
x shortcut unset mac
```

啓用 mac 短名

```sh
x shortcut enable mac
```

禁用 mac 短名

```sh
x shortcut disable mac
```

將 m 重命名為 mcli

```sh
x shortcut rename m mcli
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shortcut set](/mod/shortcut/set.md) | 設置短名和指向的命令字符串 |
| [x shortcut unset](/mod/shortcut/unset.md) | 刪除短名 |
| [x shortcut get](/mod/shortcut/get.md) | 獲取短名配置內容 |
| [x shortcut cat](/mod/shortcut/cat.md) | 查看短名配置文件內容 |
| [x shortcut init](/mod/shortcut/init.md) | 初始化當前環境可用的短名 |
| [x shortcut ls](/mod/shortcut/ls.md) | 列出所有短名 |
| [x shortcut rename](/mod/shortcut/rename.md) | 重命名短名 |
| [x shortcut disable](/mod/shortcut/disable.md) | 禁用短名 |
| [x shortcut enable](/mod/shortcut/enable.md) | 啓用短名 |
| [x shortcut compile](/mod/shortcut/compile.md) | 將短名配置編譯生成指定 Shell 的代碼文件 |
| [x shortcut default](/mod/shortcut/default.md) | 重置使用默認短名配置文件 |
| [x shortcut default_merge](/mod/shortcut/default_merge.md) | 合併使用默認短名配置文件 |
