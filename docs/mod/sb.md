---
url: /mod/sb.md
---
# x sb

`x sb` 是一個跨平台沙箱（sandbox）執行工具，用於以最小權限運行命令。

它支持類似 Deno 風格的權限控制，例如 --net 啓用網絡訪問，--tty 允許 TTY 訪問，--pwd 允許訪問當前目錄等。



在 macOS 上，它使用 `sandbox-exec` 創建臨時 profile 文件進行隔離；

在 Linux 上，使用 pledge 機制模擬最小權限運行；

對於不支持的系統可使用 `___X_CMD_SB_RUN_ANYWAY=1` 強制執行。



適用於想在不使用 Docker 的情況下，對腳本或命令運行進行權限隔離的場景。

## Examples

阻止 curl 訪問

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

允許對 "./tmp" 目錄執行寫操作。命令 `touch /tmp/test.txt` 應該成功

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

訪問 Home 目錄。命令 `ls ~` 應該成功

```sh
x sb --home ls ~
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sb airrun](/mod/sb/airrun.md) | 提供廣泛本地資源訪問（如文件系統、TTY）的同時，禁止網絡訪問 |
| [x sb editrun](/mod/sb/editrun.md) | 允許對指定目錄或文件執行修改的操作（如創建、寫入、刪除文件） |
| [x sb stdiorun](/mod/sb/stdiorun.md) | 提供高度受限的沙箱環境，禁止文件系統修改和網絡訪問 |
