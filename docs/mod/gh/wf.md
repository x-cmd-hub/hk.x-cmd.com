---
url: /mod/gh/wf.md
---
# x gh wf

`x gh action workflow` 的簡寫別名

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | 交互式表格顯示工作流信息 |
| [x gh wf ll](#x-gh-wf-ll) | 羅列存儲庫中的工作流 |
| [x gh wf view](#x-gh-wf-view) | 羅列顯示目標工作流的運行信息 |
| [x gh wf run](#x-gh-wf-run) | 通過 workflow_dispatch 事件運行工作流 |
| [x gh wf disable](#x-gh-wf-disable) | 禁用工作流 |
| [x gh wf enable](#x-gh-wf-enable) | 啓用工作流 |


### x gh wf ls

交互式表格顯示工作流信息


- **Usage**:

```sh
x gh wf ls
```

### x gh wf ll

羅列存儲庫中的工作流


- **Usage**:

```sh
x gh wf ll
```

### x gh wf view

羅列顯示目標工作流的運行信息


- **Usage**:

```sh
x gh wf view|v <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流的 ID (可通過 `x gh action workflow ls` 獲取) |


### x gh wf run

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
x gh wf run|dispatch <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流名稱 或 工作流文件相對路徑 或 .id=&lt;工作流 ID&gt; |


### x gh wf disable

禁用工作流


- **Usage**:

```sh
x gh wf disable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流的 ID (可通過 `x gh action workflow ls` 獲取) |


### x gh wf enable

啓用工作流


- **Usage**:

```sh
x gh wf enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流的 ID (可通過 `x gh action workflow ls` 獲取) |
