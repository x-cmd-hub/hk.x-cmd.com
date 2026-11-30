---
url: /mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) 是交互式 SSH 的替代品，特別適用於不穩定網絡下的遠程連接; 支持漫遊、間歇性連接、智能回顯和行編輯等功能。

本模組優先使用本地 mosh 命令，若無，將通過 pixi 下載並運行，無需安裝，不影響環境和系統依賴（暫不支持 windows）。

關於 pixi，請訪問 https://prefix.dev/ 或者 'x pixi --help'。

## Examples

連接到遠程服務器

```sh
x mosh root@192.168.1.134
```

選擇 Mosh UDP 80 端口

```sh
x mosh -p 80 root@192.168.1.134
```

使用 2222 端口連接到遠程服務器

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

相當於 'mosh -h' 命令

```sh
x mosh -- -h
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mosh --](/mod/mosh/--.md) | 直接運行 mosh 命令 |
