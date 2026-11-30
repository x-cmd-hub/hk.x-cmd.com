---
url: /mod/crush.md
---
# x crush

crush 是由 Charm 團隊使用 Go 開發的 AI 輔助工具，具備強大的代碼分析能力，支持與語言服務器協議（LSP）集成，提供流暢的交互式問答體驗。

它可在終端中運行，為開發者提供上下文感知的智能建議和代碼解釋，尤其適用於本地開發流程中的快速診斷和輔助決策。

項目地址：https://github.com/charmbracelet/crush


::: tip
使用 x gemini 和 x openai 設置的 API Key 會通過環境變量 OPENAI_API_KEY 和 GEMINI_API_KEY 傳遞給 crush 使用。
:::


## Examples

啓動交互模式運行

```sh
x crush
```

啓動並輸出調試日誌

```sh
x crush -d
```

在指定目錄下以調試模式運行

```sh
x crush -d -c /path/to/project
```

運行單條非交互式指令

```sh
x crush run "Explain the use of context in Go"
```

以危險模式運行（自動接受所有權限）

```sh
x crush -y
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x crush init](#x-crush-init) | 使用交互模式初始化 crush 模組配置 |
| [x crush cfg](#x-crush-cfg) | 管理與 crush 模組相關的配置文件和偏好設置 |
| [x crush cur](#x-crush-cur) | 管理 crush 模組的當前會話默認值 |


### x crush init

使用交互模式初始化 crush 模組配置


- **Usage**:

```sh
x crush init|--init
```

### x crush cfg

管理與 crush 模組相關的配置文件和偏好設置



::: info
- proxy: 為 API 請求設置網絡代理
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | 清除當前會話的所有默認值，並恢復為配置文件中的默認值 |
| [x crush cfg cat](#x-crush-cfg-cat) | 顯示當前會話中所有默認值 |
| [x crush cfg set](#x-crush-cfg-set) | 設置 crush 模組使用的會話默認值 |


### x crush cfg clear

清除當前會話的所有默認值，並恢復為配置文件中的默認值


- **Usage**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

顯示當前會話中所有默認值


- **Usage**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

設置 crush 模組使用的會話默認值


- **Usage**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `proxy=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | 代理配置 |


### x crush cfg set proxy=

代理配置


- **Usage**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

管理 crush 模組的當前會話默認值



::: info
- proxy: 為 API 請求設置網絡代理
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | 設置 crush 模組使用的會話默認值 |


### x crush cur set

設置 crush 模組使用的會話默認值


- **Usage**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `proxy=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | 代理配置 |


### x crush cur set proxy=

代理配置


- **Usage**:

```sh
x crush cur|--cur set proxy=
```