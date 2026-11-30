---
url: /mod/bakman/backup.md
---
# x bakman backup

創建帶時間戳的文件備份

## Examples

示例: 備份單個文件

```sh
x bakman backup /path/to/config.json
```

示例: 批量備份多個配置文件

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## Usage

```sh
x bakman backup <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要備份的文件路徑（支持多個） |
