---
url: /mod/root/repoint.md
---
# x root repoint

管理 x-cmd 根目錄（`___X_CMD_ROOT`）的實際指向 — 把根目錄實例文件夾遷移到其它位置，原位置留下符號鏈接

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

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | 查看 x-cmd 根目錄實際指向的路徑（解析符號鏈接後的真實路徑） |
| [x root repoint apply](#x-root-repoint-apply) | 把 x-cmd 根目錄實例文件夾遷移到目標路徑，並讓 `___X_CMD_ROOT` 通過符號鏈接指向它（目標路徑必須不存在） |
| [x root repoint revoke](#x-root-repoint-revoke) | 撤銷 repoint — 把根目錄實例文件夾移回 `___X_CMD_ROOT` 默認路徑，並移除符號鏈接 |


### x root repoint current

查看 x-cmd 根目錄實際指向的路徑（解析符號鏈接後的真實路徑）


- **Usage**:

```sh
x root repoint current
```

### x root repoint apply

把 x-cmd 根目錄實例文件夾遷移到目標路徑，並讓 `___X_CMD_ROOT` 通過符號鏈接指向它（目標路徑必須不存在）


- **Examples**:

把根目錄實例文件夾遷移到 ~/disk2/x-cmd-root，`___X_CMD_ROOT` 變為指向它的符號鏈接

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **Usage**:

```sh
x root repoint apply <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標文件夾路徑（必須不存在，遷移時會自動創建） |


### x root repoint revoke

撤銷 repoint — 把根目錄實例文件夾移回 `___X_CMD_ROOT` 默認路徑，並移除符號鏈接


- **Examples**:

移回默認路徑，恢復 `___X_CMD_ROOT` 為真實文件夾

```sh
x root repoint revoke
```

- **Usage**:

```sh
x root repoint revoke
```