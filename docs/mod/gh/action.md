---
url: /mod/gh/action.md
---
# x gh action

GitHub action 管理

## Examples

羅列存儲庫中的工作流

```sh
x gh action workflow ls --repo <owner/repo>
```

羅列顯示目標工作流的運行信息

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

羅列儲存庫中的工作流的運行信息

```sh
x gh action run ls --repo <owner/repo>
```

從 &lt;owner/repo&gt; 倉庫中 下載 &lt;artifact_id&gt; 構建產物

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh action workflow](/mod/gh/action-workflow.md) | 工作流管理 |
| [x gh action run](/mod/gh/action-run.md) | 工作流運行管理 |
| [x gh action artifact](/mod/gh/action-artifact.md) | 構建產物管理 |
