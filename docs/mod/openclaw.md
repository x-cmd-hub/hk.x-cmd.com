---
url: /mod/openclaw.md
---
# x openclaw

OpenClaw 是一款你可以在自己設備上運行的個人 AI 助手。

本模組可以幫你一鍵式環境初始化，支持自動檢測並安裝 OpenClaw 及其所需的最新版本依賴環境。

Project: https://github.com/openclaw/openclaw

## Examples

安裝 OpenClaw 及其所需的最新版本依賴環境。

```sh
x openclaw --install
```

配置 OpenClaw 接入企業微信

```sh
x openclaw --setup qywx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openclaw --install](/mod/openclaw/--install.md) | 安裝 OpenClaw 及其所需的最新版本依賴環境。 |
| [x openclaw --uninstall](/mod/openclaw/--uninstall.md) | 卸載 OpenClaw，包括二進制文件、網關服務、配置文件和工作區。 |
| [x openclaw --setup](/mod/openclaw/--setup.md) | 快速配置 OpenClaw 的模型、聊天軟件等。 |
| [x openclaw service](/mod/openclaw/service.md) | 管理 Gateway 服務 |
