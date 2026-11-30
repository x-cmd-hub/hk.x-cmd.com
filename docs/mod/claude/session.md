---
url: /mod/claude/session.md
---
# x claude session

管理 Claude Code 的本地會話數據

## Examples

啓動 FZF App，以交互方式瀏覽和管理本地會話（等同於 x claude sess fz）

```sh
x claude sess
```

以 TSV 格式列出所有項目下的會話

```sh
x claude sess ls -a -t
```

預演刪除指定會話，僅顯示將被移除的內容

```sh
x claude sess rm --dry-run <sessionId>
```

批量刪除指定的本地會話

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

以簡明易讀的形式預覽指定會話內容

```sh
x claude sess preview <sessionId>
```

提取指定會話內容到默認目錄

```sh
x claude sess extract --session <sessionId>
```

提取指定會話內容到 ./out 目錄

```sh
x claude sess extract --session <sessionId> --output ./out
```

導出當前項目的會話數據

```sh
x claude sess export
```

導出當前項目的會話數據到 backup.tar.gz 文件

```sh
x claude sess export -p . -o backup.tar.gz
```

導出當前項目的會話數據並上傳到 hub

```sh
x claude sess export -o -
```

從 backup.tar.gz 導入會話數據到當前項目

```sh
x claude sess import backup.tar.gz
```

從 backup.tar.gz 導入會話數據到指定項目

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | 啓動 FZF App，以交互方式瀏覽和管理本地會話 |
| [x claude session ls](#x-claude-session-ls) | 列出本地已保存的會話 |
| [x claude session rm](#x-claude-session-rm) | 刪除指定的本地會話 |
| [x claude session cat](#x-claude-session-cat) | 輸出指定會話的完整對話數據 |
| [x claude session preview](#x-claude-session-preview) | 以簡明易讀的形式預覽指定會話內容 |
| [x claude session extract](#x-claude-session-extract) | 提取會話內容到結構化目錄 |
| [x claude session export](#x-claude-session-export) | 導出項目的會話數據到備份文件 |
| [x claude session import](#x-claude-session-import) | 從備份文件導入會話數據到項目 |


### x claude session fz

啓動 FZF App，以交互方式瀏覽和管理本地會話


- **Usage**:

```sh
x claude session|sess fz
```

### x claude session ls

列出本地已保存的會話


- **Usage**:

```sh
x claude session|sess ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all`, `-a` | 列出所有項目下的會話 |
| `--project`, `-p` | 僅列出當前項目的會話 |
| `--csv`, `-c` | 以 CSV 格式輸出結果 |
| `--tsv`, `-t` | 以 TSV 格式輸出結果 |
| `--json`, `-j` | 以 JSON 格式輸出結果 |


### x claude session rm

刪除指定的本地會話


- **Usage**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 會話 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--forced`, `-f` | 強制刪除會話，不進行確認 |
| `--dry-run` | 僅顯示將被刪除的內容，不執行實際刪除 |


### x claude session cat

輸出指定會話的完整對話數據


- **Usage**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 會話 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--full` | 輸出完整對話內容 |
| `--part` | 僅輸出第一次和最後一次對話 |
| `--csv`, `-c` | 以 CSV 格式輸出結果 |
| `--tsv`, `-t` | 以 TSV 格式輸出結果 |
| `--json`, `-j` | 以 JSON 格式輸出結果 |


### x claude session preview

以簡明易讀的形式預覽指定會話內容


- **Usage**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 會話 ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--full` | 預覽完整對話內容 |
| `--part` | 僅預覽第一次和最後一次對話 |


### x claude session extract

提取會話內容到結構化目錄


- **Usage**:

```sh
x claude session|sess extract [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--session` |  | 指定會話 ID |
| `--output` |  | 指定輸出目錄路徑（可選） |


### x claude session export

導出項目的會話數據到備份文件


- **Usage**:

```sh
x claude session|sess export [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--project` |  | 指定要導出的項目路徑 |
| `-o`, `--output` |  | 指定輸出文件路徑，使用 "-" 表示上傳到 hub |


### x claude session import

從備份文件導入會話數據到項目


- **Usage**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 備份文件路徑 |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--project` |  | 指定要導入到的項目路徑 |
| `-i`, `--input` |  | 指定輸入備份文件路徑 |
