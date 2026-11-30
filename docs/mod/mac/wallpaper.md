---
url: /mod/mac/wallpaper.md
---
# x mac wallpaper

桌面壁紙管理

## Examples

查看桌面 1 使用的壁紙

```sh
x mac wallpaper info 1
```

更換當前桌面的壁紙為 "$HOME/xcmd.png" 圖片

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | 獲取指定桌面壁紙路徑。(默認為1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | 設置桌面壁紙為指定文件路徑的圖片。(需要在非全屏狀態下設置) |


### x mac wallpaper info

獲取指定桌面壁紙路徑。(默認為1)


- **Usage**:

```sh
x mac wallpaper info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 桌面編號 |


### x mac wallpaper set

設置桌面壁紙為指定文件路徑的圖片。(需要在非全屏狀態下設置)


- **Usage**:

```sh
x mac wallpaper set <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 圖片路徑 |
| `#2` | 桌面編號（默認為當前桌面） |
