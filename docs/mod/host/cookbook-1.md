---
url: /mod/host/cookbook-1.md
---

# x host - 本地 host 表管理

`x host` 模組用於管理本地主機名與 IP 地址之間的映射關係，方便在本地進行域名解析和測試。  它提供查看、添加、修改和刪除主機名映射的功能。

::: warning
注意:
1. `x host` 當前的所有操作都是圍繞 `/etc/hosts` 文件進行的; 部分系統可能使用其他文件接管主機名解析，這時 `x host` 模組可能無法生效.
2. 修改 `/etc/hosts` 文件會影響整個系統，也因此需要 sudo 權限.
:::

## 查看主機名映射關係

使用 `cat` 命令可以查看當前所有主機名與 IP 地址的映射關係：

```bash
x host cat
```

可以簡寫為

```bash
x host
```

## 獲取指定主機名的 IP 地址

使用 `get` 命令可以獲取指定主機名在本地配置中映射的 IP 地址：

```bash
x host get localhost
```

這將返回 `localhost` 對應的 IP 地址。  你可以替換 `localhost` 為你想要查詢的任何主機名。  如果主機名不存在映射，則不會返回任何結果。  命令會提示你輸入主機名，你可以使用 `___x_cmd_host___advise_get_candidate` 獲取候選主機名列表。

## 編輯主機名映射關係

使用 `ed` 命令可以添加、修改或刪除主機名映射關係。

### 添加或修改映射關係

使用 `=` 符號連接主機名和 IP 地址，例如：

```bash
x host ed hub.x-cmd.com=192.168.3.1
```

這將添加或修改 `hub.x-cmd.com` 的映射，使其指向 `192.168.3.1`。  如果 `hub.x-cmd.com` 已經存在，則會更新其 IP 地址；否則，會添加新的映射。

### 刪除映射關係

使用 `-` 前綴刪除指定主機名的映射關係：

```bash
x host ed -hub.x-cmd.com
```

這將刪除 `hub.x-cmd.com` 的映射關係。

## 使用示例

以下是一些 `x host` 命令的示例：

::::ul
:::li 查看所有映射
`x host cat`
:::

:::li 獲取 localhost 的 IP
`x host get localhost`
:::

:::li 添加 hub.x-cmd.com 的映射
`x host ed hub.x-cmd.com=192.168.3.1`
:::

:::li 刪除 hub.x-cmd.com 的映射
`x host ed -hub.x-cmd.com`
:::
::::

通過 `x host` 模組，你可以方便地管理本地主機名與 IP 地址的映射，從而簡化本地開發和測試環境的配置。
