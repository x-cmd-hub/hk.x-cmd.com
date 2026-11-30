---
url: /mod/gh/action-workflow.md
---
# x gh action workflow

工作流管理

## Examples

羅列存儲庫中的工作流

```sh
x gh action workflow ls --repo <owner/repo>
```

羅列顯示目標工作流的運行信息

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

通過 workflow_dispatch 事件運行工作流

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | 交互式表格顯示工作流信息 |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | 羅列存儲庫中的工作流 |
| [x gh action workflow view](#x-gh-action-workflow-view) | 羅列顯示目標工作流的運行信息 |
| [x gh action workflow run](#x-gh-action-workflow-run) | 通過 workflow_dispatch 事件運行工作流 |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | 禁用工作流 |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | 啓用工作流 |


### x gh action workflow ls

交互式表格顯示工作流信息


- **Usage**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

羅列存儲庫中的工作流


- **Usage**:

```sh
x gh action workflow ll
```

### x gh action workflow view

羅列顯示目標工作流的運行信息


- **Usage**:

```sh
x gh action workflow view|v <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流的 ID (可通過 `x gh action workflow ls` 獲取) |


### x gh action workflow run

通過 workflow_dispatch 事件運行工作流


- **Examples**:

通過 workflow_dispatch 事件運行 &lt;workflow 名為 Lint&gt; 工作流

```sh
x gh action workflow run --repo <owner/repo> Lint
```

通過 workflow_dispatch 事件運行 &lt;遠程文件 .github/workflows/lint.yml&gt; 工作流並傳遞定義的鍵值對 JSON 參數

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

通過 workflow_dispatch 事件運行工作流並傳遞標準輸入流的鍵值對 JSON 參數

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **Usage**:

```sh
x gh action workflow run|dispatch <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流名稱 或 工作流文件相對路徑 或 .id=&lt;工作流 ID&gt; |


### x gh action workflow disable

禁用工作流


- **Usage**:

```sh
x gh action workflow disable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流的 ID (可通過 `x gh action workflow ls` 獲取) |


### x gh action workflow enable

啓用工作流


- **Usage**:

```sh
x gh action workflow enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流的 ID (可通過 `x gh action workflow ls` 獲取) |
