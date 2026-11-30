---
url: /mod/ccmd.md
---
# x ccmd

緩存命令執行結果，避免重複執行耗時命令。

支持設置緩存過期時間（n[smhdw] 格式），自動處理緩存失效和更新。

適用於 curl、複雜查詢等耗時操作的緩存加速。


::: tip **默認執行方式**: `x ccmd -- <command>` 直接緩存命令輸出
**時間單位**: s(秒), m(分), h(時), d(天), w(周) - 默認 1d

**使用示例**: `x ccmd 1h -- curl https://api.example.com/data`



**注意**: 執行 exec 子命令時，-- 是必須的，用於分隔 ccmd 參數和要執行的命令
:::


## Examples

示例: 緩存 ls 命令結果（默認1天）

```sh
x ccmd -- ls -la
```

示例: 緩存1小時的 HTTP 請求結果

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

示例: 緩存30分鐘的 IP 地理查詢

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

示例: 查看 curl 命令的緩存路徑

```sh
x ccmd which curl
```

示例: 清除 curl 命令的緩存

```sh
x ccmd invalidate curl
```

示例: 清除所有緩存

```sh
x ccmd clear
```

示例: 使用自定義緩存目錄

```sh
x ccmd setup /tmp/my-cache
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ccmd which](/mod/ccmd/which.md) | 查看指定命令的緩存文件路徑 |
| [x ccmd clear](/mod/ccmd/clear.md) | 清除所有緩存文件 |
| [x ccmd invalidate](/mod/ccmd/invalidate.md) | 清除指定命令的緩存，下次執行將重新生成 |
| [x ccmd setup](/mod/ccmd/setup.md) | 設置自定義緩存目錄（默認使用系統臨時目錄） |
| [x ccmd teardown](/mod/ccmd/teardown.md) | 清理並刪除自定義緩存目錄設置 |
| [x ccmd exec](/mod/ccmd/exec.md) | 執行命令並緩存結果（默認子命令） |
| [x ccmd v1](/mod/ccmd/v1.md) | v1 API 接口（內部使用） |
| [x ccmd _x_cmd_advise_json](/mod/ccmd/_x_cmd_advise_json.md) | 生成 advise JSON（內部使用） |
