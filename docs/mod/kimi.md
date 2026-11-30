---
url: /mod/kimi.md
---
# x kimi

kimi-cli 是由 Moonshot AI 推出的開源命令列智能助手，旨在將傳統命令列與 AI 編程能力深度融合，為開發者提供更高效的終端工作流體驗。

本模組基於 kimi-cli 構建，提供安裝、升級、卸載等一站式管理功能，同時優化了 CLI 工具的配置與使用流程，使用户能夠更便捷地在本地終端啓動和管理 Kimi CLI 工具。

## Examples

使用 Kimi Code

```sh
x kimi
```

升級 kimi-cli 到最新版本

```sh
x kimi --upgrade
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x kimi --install](/mod/kimi/--install.md) | 安裝 kimi-cli 工具，使用 uv 包管理器和 Python 3.13 |
| [x kimi --upgrade](/mod/kimi/--upgrade.md) | 升級 kimi-cli 到最新版本 |
| [x kimi --uninstall](/mod/kimi/--uninstall.md) | 卸載 kimi-cli 工具及其相關依賴 |
| [x kimi init](/mod/kimi/init.md) | 使用交互模式初始化配置 |
| [x kimi --cur](/mod/kimi/--cur.md) | 當前會話默認值管理 |
| [x kimi --cfg](/mod/kimi/--cfg.md) | 配置管理，可管理 apikey、請求默認代理等配置 |
| [x kimi --](/mod/kimi/--.md) | 執行 kimi-cli 命令，如果未安裝則自動安裝 |
