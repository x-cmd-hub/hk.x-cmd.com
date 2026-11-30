---
url: /mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

單次非交互式執行 AI 簡單任務，發送提示詞後自動運行命令/修改文件並退出


::: tip request vs job 的選擇：
- request: 一次性問答，如"解釋代碼"、"生成正則"


- job: 複雜長期任務，需要多輪迭代自動執行，如"重構整個模組"
:::

::: tip 安全與權限警告：
`x agent request` 設計為無人值守執行，內部會開啓 AI 工具的自動執行權限：


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi 等：對應 yolo / auto-approve 模式



這意味着 AI 會自動運行命令、讀寫文件、修改代碼，**不會彈出確認提示**。



建議只在隔離環境、容器、CI 或已做好備份的本地項目中使用。
:::


## Examples

示例: 單次問答——解釋代碼

```sh
x agent request "Explain this code"
```

示例: 指定 AI 工具 + 附加代碼文件進行評審

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

示例: 附加多個文件，生成 API 文檔

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

示例: 生成內容並保存到文件（強制覆蓋）

```sh
x agent request --output result.md --overwrite "Write a README"
```

示例: 要求 JSON 格式輸出，便於腳本解析

```sh
x agent request --json "List all exported functions in this module"
```

示例: 綁定工作目錄，AI 可以讀寫項目文件

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

示例: 簡單轉換任務，跳過思考節省 token

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

示例: 只讀模式分析代碼，禁止修改文件和執行命令

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

示例: 允許讀寫文件，但禁止執行命令

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

示例: 管道輸入 + AI 分析

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## Usage

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 提示詞內容，支持自然語言描述任務 |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--harness` |  | 指定 AI 工具（覆蓋默認配置） |
| `-f`, `--file` |  | 附加文件到提示詞，文件內容會注入到提示詞中（可多次使用） |
| `-o`, `--output` |  | 將 AI 響應保存到指定文件，配合 --overwrite 可強制覆蓋 |
| `--tool` |  | 粗粒度限制 AI 的可操作範圍，默認 all 表示不限制。

僅 x-chat、claude harness 支持，其他 harness 會忽略並提示警告。

可選值：
- all: 不限制（默認），保持各 harness 原有的自動執行權限
- read-only: 只允許讀取/搜索（讀文件、grep/glob、網絡搜索），禁止修改文件和執行命令
- read-write: read-only + 允許讀寫文件，禁止執行命令 |
| `--stdout-file` |  | 捕獲 AI 執行過程中的標準輸出到文件 |
| `--stderr-file` |  | 捕獲 AI 執行過程中的錯誤輸出到文件 |
| `--timeout` |  | 請求超時時間（秒），0 表示不超時 |
| `--workspace` |  | 綁定工作目錄，啓用狀態記憶，AI 可以在工作目錄中創建/讀取狀態文件 |
| `--session-desc` |  | 自定義當前 session 的描述 |
| `--reference-workspace` |  | 引用外部工作空間作為只讀上下文，不修改外部目錄 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--overwrite` | 強制覆蓋已存在的輸出文件（需配合 --output） |
| `--debug` | 輸出原始 JSON 和事件日誌，用於排查問題 |
| `--json` | 要求 AI 以 JSON 格式輸出，方便腳本解析 |
| `--pipe` | 從管道/標準輸入讀取內容附加到提示詞 |
| `--new-workspace-session` | 綁定 workspace 但每次 request 都新建 session |
| `--no-thinking` | 跳過 AI 思考過程，直接輸出結果（節省 token） |
