---
url: /mod/root.md
---
# x root

x-cmd 根目錄管理

## Examples

查看 x-cmd 根目錄實際指向的路徑

```sh
x root repoint
```

把根目錄實例文件夾遷移到 ~/disk2/x-cmd-root，原路徑 ___X_CMD_ROOT 保留為指向它的符號鏈接

```sh
x root repoint apply ~/disk2/x-cmd-root
```

撤銷 repoint，把根目錄實例文件夾移回默認路徑

```sh
x root repoint revoke
```

列出 x-cmd 所有關鍵變量和對應的目錄路徑

```sh
x root
```

激活 dotconfig 鏈接，將配置移動到 ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x root ls](/mod/root/ls.md) | 列出 x-cmd 所有關鍵變量和對應的目錄路徑 |
| [x root repoint](/mod/root/repoint.md) | 管理 x-cmd 根目錄（`___X_CMD_ROOT`）的實際指向 — 把根目錄實例文件夾遷移到其它位置，原位置留下符號鏈接 |
| [x root dotconfig](/mod/root/dotconfig.md) | 將 x-cmd 模組配置映射到 ~/.config，方便 chezmoi 等工具進行全局同步 |
