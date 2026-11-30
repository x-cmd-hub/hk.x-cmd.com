---
url: /mod/bakman.md
---
# x bakman

簡單的文件備份和恢復工具。



功能特性：
- 自動為文件添加時間戳備份
- 支持列出、恢復和清理歷史備份
- 備份文件按原始路徑結構存儲


::: tip 備份存儲位置: $___X_CMD_ROOT_DATA/bakman/
時間戳格式: YYMMDD_HHMMSS
:::


## Examples

示例: 備份單個文件

```sh
x bakman backup /path/to/config.json
```

示例: 批量備份多個配置文件

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

示例: 列出所有備份

```sh
x bakman list
```

示例: 列出指定文件的所有備份版本

```sh
x bakman list /path/to/config.json
```

示例: 恢復到最新版本

```sh
x bakman restore /path/to/config.json
```

示例: 恢復到指定版本

```sh
x bakman restore /path/to/config.json 260319_075050
```

示例: 顯示最新備份的完整路徑

```sh
x bakman latest /path/to/config.json
```

示例: 清理舊備份，保留最新的5個（默認）

```sh
x bakman clean /path/to/config.json
```

示例: 自定義保留數量，保留最新的10個

```sh
x bakman clean /path/to/config.json 10
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bakman backup](/mod/bakman/backup.md) | 創建帶時間戳的文件備份 |
| [x bakman restore](/mod/bakman/restore.md) | 從備份恢復文件 |
| [x bakman list](/mod/bakman/list.md) | 列出備份文件 |
| [x bakman clean](/mod/bakman/clean.md) | 清理舊備份，保留指定數量的最新備份 |
| [x bakman latest](/mod/bakman/latest.md) | 顯示文件的最新備份路徑 |
