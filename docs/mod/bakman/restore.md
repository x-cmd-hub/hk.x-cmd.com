---
url: /mod/bakman/restore.md
---
# x bakman restore

從備份恢復文件

## Examples

示例: 恢復最新版本

```sh
x bakman restore /path/to/config.json
```

示例: 恢復指定版本

```sh
x bakman restore /path/to/config.json 260319_075050
```

## Usage

```sh
x bakman restore <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 要恢復的文件路徑 |
| `#2` | 備份版本時間戳（可選，默認最新） |
