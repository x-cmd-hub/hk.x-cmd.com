---
url: /mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

管理 x claw 後台服務


::: tip 也可以通過 x claw start/stop/restart/status/log 直接調用對應服務操作。
install/uninstall 用於註冊或移除開機自啓動。
:::


## Examples

示例: 啓動 claw 後台服務

```sh
x claw service start
```

示例: 註冊 claw 開機自啓動

```sh
x claw service install
```

示例: 移除 claw 開機自啓動

```sh
x claw service uninstall
```

示例: 查看 claw 服務狀態

```sh
x claw service status
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | 啓動 x claw 後台服務 |
| [x claw service stop](#x-claw-service-stop) | 停止 x claw 後台服務 |
| [x claw service restart](#x-claw-service-restart) | 重啓 x claw 後台服務 |
| [x claw service status](#x-claw-service-status) | 查看 x claw 服務狀態 |
| [x claw service log](#x-claw-service-log) | 查看 x claw 服務日誌 |
| [x claw service install](#x-claw-service-install) | 註冊 x claw 開機自啓動 |
| [x claw service uninstall](#x-claw-service-uninstall) | 移除 x claw 開機自啓動 |


### x claw service start

啓動 x claw 後台服務



::: tip 僅啓動 x-claw-service 後台服務，不會自動連接任何 IM 平台。
啓動後可通過 `x claw connect <im>` 連接指定平台，例如：

  x claw connect weixin

  x claw connect telegram

  x claw connect qywx

  x claw connect feishu:groups

  x claw connect feishu:oc_xxx

如果啓動時檢測到有已激活的 IM 聊天，服務心跳會自動保持其連接；

如果沒有，會提示一個推薦的可連接平台。
:::


- **Examples**:

場景: 啓動 claw 後台服務

```sh
x claw start
```

場景: 啓動後手動連接微信

```sh
x claw connect weixin
```

場景: 啓動後手動連接飛書所有羣聊

```sh
x claw connect feishu:groups
```

- **Usage**:

```sh
x claw service start
```

### x claw service stop

停止 x claw 後台服務



::: tip
停止 X-Claw 後台服務及心跳進程。如需斷開 IM 連接，請使用 `x claw disconnect`。
:::


- **Examples**:

場景: 完全停止 claw 後台服務和心跳進程

```sh
x claw stop
```

- **Usage**:

```sh
x claw service stop
```

### x claw service restart

重啓 x claw 後台服務



::: tip 重啓 x-claw-service 後台服務，並自動恢復所有已激活的 IM 連接。
如果沒有已激活的 IM 聊天，重啓後不會自動連接任何平台。

連接/斷開 IM 請使用 `x claw connect <im>` / `x claw disconnect <im>`。
:::


- **Examples**:

場景: 重啓服務並恢復已激活的 IM 連接

```sh
x claw restart
```

場景: 修改配置後重啓整個網關

```sh
x claw restart
```

- **Usage**:

```sh
x claw service restart
```

### x claw service status

查看 x claw 服務狀態



::: tip 默認輸出為人類友好的分塊文本格式，包含 Overview / Heartbeat / IM Connections / Cron Jobs。
需要機器可讀數據時，使用 `x claw status --yaml`。
:::


- **Examples**:

場景: 快速檢查網關服務是否運行，以及各 IM 連接和 Agent 狀態

```sh
x claw status
```

場景: 輸出 YAML 格式供腳本解析

```sh
x claw status --yaml
```

- **Usage**:

```sh
x claw service status [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yaml` | 輸出機器可讀的 YAML 格式（與原 x claw status 行為一致） |


### x claw service log

查看 x claw 服務日誌



::: tip 日誌包含所有 IM 平台的消息處理和心跳記錄。
默認顯示最近 50 條日誌，並接入實時 tail。

支持多行日誌條目（如 Agent 輸出）。

默認會隱藏 `D|claw:` 的 debug 日誌，使用 --debug 可顯示全部。

心搏日誌帶有 [HB] 前綴，便於區分。
:::


- **Examples**:

場景: 實時查看最近 50 條日誌，排查最近的消息處理或心跳問題

```sh
x claw log
```

場景: 查看最近 30 分鐘的日誌

```sh
x claw log --since 30m
```

場景: 查看最近 100 條日誌條目

```sh
x claw log --last 100
```

場景: 查看完整歷史日誌

```sh
x claw log --all
```

場景: 查看完整日誌，包括 claw debug 信息

```sh
x claw log --debug
```

- **Usage**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--since` |  | 只輸出指定時間以來的日誌 |
| `--last` |  | 只輸出最近 N 個頂層日誌條目 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | 輸出完整歷史日誌（默認只顯示最近 50 條） |
| `--debug` | 顯示 claw 模組的 debug 日誌（默認隱藏） |


### x claw service install

註冊 x claw 開機自啓動



::: tip 註冊前如果服務未運行，會先嚐試啓動服務。
註冊後系統重啓時會自動拉起 claw 後台服務。
:::


- **Examples**:

示例: 註冊 claw 開機自啓動

```sh
x claw service install
```

示例: 部署後設置服務隨系統啓動

```sh
x claw service install
```

- **Usage**:

```sh
x claw service install
```

### x claw service uninstall

移除 x claw 開機自啓動



::: tip
卸載後服務不會隨系統啓動，但當前運行中的服務不會被停止。
:::


- **Examples**:

示例: 移除 claw 開機自啓動

```sh
x claw service uninstall
```

示例: 卸載前清理系統啓動項

```sh
x claw service uninstall
```

- **Usage**:

```sh
x claw service uninstall
```