---
url: /mod/gh/anyrun.md
---
# x gh anyrun

通過 GitHub Actions 遠程運行腳本


::: info 第一步（每個倉庫一次）：`x gh anyrun init -r <owner/repo>`
向倉庫上傳 workflow，首次 `run` 前必須先執行。
:::

::: info 本地腳本按擴展名執行：`.sh` → bash，`.py` → python3，`.js`/`.ts` → bun。
內聯命令前加 `--`。`run` 會等待並打印 `output.log`；僅有 Run ID 時用 `wait`。

更新 workflow 模板後需重新 `init`。
:::

::: tip 適合一次性任務、外網探測、或不想在本地執行的腳本。
runner 為 ubuntu-latest，自帶 bash、python3、bun；其他工具請在腳本內安裝。
:::


## Examples

示例: 對目標倉庫做一次 workflow 初始化

```sh
x gh anyrun init -r <owner/repo>
```

示例: 運行內聯 shell 命令並打印輸出

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

示例: 在乾淨的 Ubuntu runner 上運行管道命令

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

示例: 上傳並運行本地 shell 腳本

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

示例: 用 python3 運行本地 Python 腳本

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

示例: 用 bun 運行本地 TypeScript 文件

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

場景: 使用 dev 分支上的 workflow 運行腳本

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

場景: 等待已觸發的 run 並打印輸出

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | 初始化倉庫中的 anyrun workflow |
| [x gh anyrun run](#x-gh-anyrun-run) | 在 GitHub Actions 上運行腳本 |
| [x gh anyrun wait](#x-gh-anyrun-wait) | 等待 workflow run 完成 |


### x gh anyrun init

初始化倉庫中的 anyrun workflow



::: info 向目標倉庫上傳 `.github/workflows/x-cmd-gh-anyrun.yml`。
每個倉庫只需初始化一次；若本地更新了 workflow 模板，需重新執行 `init` 同步到遠端。
:::


- **Examples**:

示例: 對目標倉庫做一次初始化

```sh
x gh anyrun init -r <owner/repo>
```

示例: 將 workflow 上傳到指定分支

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

場景: 更新 anyrun workflow 模板後重新上傳

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **Usage**:

```sh
x gh anyrun init
```

### x gh anyrun run

在 GitHub Actions 上運行腳本



::: info 第一步（每個倉庫一次）：`x gh anyrun init -r <owner/repo>`
在該倉庫首次 `run` 前必須先執行。
:::

::: info 本地腳本按擴展名執行：`.sh` → bash，`.py` → python3，`.js`/`.mjs`/`.cjs`/`.ts` → bun。
內聯命令前加 `--`。`run` 會等待並打印 `output.log`。
:::

::: tip 內聯命令在 runner 上會寫成 `inline-command.sh`，再用 bash 執行。
若觸發後未自動等到結果，記下輸出的 Run ID，用 `x gh anyrun wait -r <owner/repo> <run_id>` 繼續等待。
:::

::: tip
runner 為 ubuntu-latest，自帶 bash、python3、bun；其他工具請在腳本內安裝。
:::


- **Examples**:

示例: 運行一條內聯 shell 命令

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

示例: 帶引號空格的內聯命令（全程保留參數）

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

示例: 在乾淨的 Ubuntu runner 上運行管道命令

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

示例: 上傳並運行本地 shell 腳本

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

示例: 用 python3 運行本地 Python 腳本

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

示例: 用 bun 運行本地 TypeScript 文件

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

示例: 用 bun 運行本地 ESM JavaScript 文件

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

場景: 使用 dev 分支上的 workflow 運行腳本（需先在該分支 init）

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **Usage**:

```sh
x gh anyrun run <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 內聯命令或本地腳本路徑。可用 `--` 分隔選項與命令參數 |


### x gh anyrun wait

等待 workflow run 完成



::: info 每 10 秒輪詢 run 狀態直至完成，隨後下載 `x-cmd-gh-anyrun-output` 並打印 `output.log`。
`run` 已內置等待；僅在分離觸發或需重試等待時使用 `wait`。
:::


- **Examples**:

示例: 等待指定 run 並打印輸出

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

場景: 列出 anyrun 運行記錄以獲取 run ID

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **Usage**:

```sh
x gh anyrun wait <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 運行 ID（由 `x gh anyrun run` 輸出，也可通過 `x gh action run ll` 獲取） |
