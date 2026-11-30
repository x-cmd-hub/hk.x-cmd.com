---
url: /mod/host.md
---
# x host

通過 /etc/hosts 文件管理本地主機名到 IP 地址的映射。

提供安全編輯功能，包括自動備份和 sudo 權限處理。


::: tip 使用 'x host' 或 'x host app' 進行帶分頁的交互式顯示
使用 'x host cat' 在管道腳本中獲取完整輸出

編輯功能需要 sudo 權限修改 /etc/hosts
:::


## Examples

示例: 智能分頁顯示 hosts 文件

```sh
x host
```

示例: 查看所有主機名映射(適合管道)

```sh
x host cat
```

示例: 獲取 localhost 的 IP 地址

```sh
x host get localhost
```

示例: 添加本地開發域名映射

```sh
x host ed myapp.local=192.168.1.100
```

示例: 刪除指定主機名映射

```sh
x host ed -myapp.local
```

示例: 交互式模糊查找 hosts

```sh
x host fz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x host cat](/mod/host/cat.md) | 顯示 hosts 文件內容 |
| [x host get](/mod/host/get.md) | 獲取指定主機名的 IP 地址 |
| [x host ed](/mod/host/ed.md) | 編輯 hosts 文件條目 |
| [x host fz](/mod/host/fz.md) | 交互式模糊查找 hosts |
| [x host app](/mod/host/app.md) | 智能分頁顯示 hosts |
