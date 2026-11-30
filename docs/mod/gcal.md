---
url: /mod/gcal.md
---
# x gcal

本增強模組為 GNU gcal 提供了封裝，便於用户進行配置與行為自定義，並進一步增強其實用功能。

## Examples

啓動交互式配置，設置國家代碼和日曆格式

```sh
x gcal --init
```

打印本月日曆

```sh
x gcal
```

打印 2025 年的日曆

```sh
x gcal 2025
```

列出所有支持的節假日國家代碼

```sh
x gcal cc
```

配置日曆以使用中國法定節假日

```sh
x gcal --cfg cc=CN
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gcal -hh](/mod/gcal/-hh.md) | 顯示擴展幫助文本並退出程序 |
| [x gcal -L](/mod/gcal/-L.md) | 顯示軟件許可證並退出程序 |
| [x gcal -V](/mod/gcal/-V.md) | 顯示版本信息並退出程序 |
| [x gcal -p](/mod/gcal/-p.md) | 通過外部 `less` 分頁器輸出結果 |
| [x gcal init](/mod/gcal/init.md) | 使用交互模式初始化配置 |
| [x gcal cfg](/mod/gcal/cfg.md) | 管理配置文件和偏好設置，例如國家代碼和日曆類型 |
| [x gcal cur](/mod/gcal/cur.md) | 當前會話默認值管理 |
| [x gcal cc](/mod/gcal/cc.md) | 顯示支持的國家節假日代碼列表 |
| [x gcal --runmain](/mod/gcal/--runmain.md) | 直接執行 gcal 命令（會優先使用系統已安裝的 gcal，否則使用 pixi exec 提供的 gcal） |
