---
url: /mod/epoch.md
---
# x epoch

獲取 / 計算 / 檢查 Unix 時間戳；支持秒 / 毫秒 / 差值 / 範圍 / 文件 store


::: tip
腳本計時：開頭 `start=$(x epoch ms)`，結尾 `x epoch minus "$start"`，再加 -H 出 1h30m 格式
:::

::: tip
token 或緩存快過期了？用 `x epoch now --le 5m <ts>` 判斷，或 `x epoch store is --le 5m <key>` 判斷 store 文件
:::

::: tip
多個腳本共享同一份緩存/鎖文件？放 store 裏：默認 $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;，用 --store 改目錄
:::

::: tip
`_` 結尾的子命令（get_/ms_/real_/real3_/now_/minus_/read_）是靜默變體：把結果寫入 x_，便於在腳本里繼續處理
:::


## Examples

示例: 當前秒級時間戳

```sh
x epoch get
```

示例: 當前毫秒精度時間戳（帶小數）

```sh
x epoch real
```

示例: 該時間戳距今的秒數

```sh
x epoch minus 1710000000
```

示例: 標記 build 產物的寫入時間

```sh
x epoch store write build-artifacts
```

場景: 校驗 token 是否在 10 分鐘到 1 小時之間（防快過期）

```sh
x epoch now --le 1h --ge 10m 1710000000
```

場景: 校驗用户緩存目錄裏的時間戳是否在 5 分鐘內

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

場景: 標記軟件包元數據 + 7 天 TTL 完整流程

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

場景: 用户緩存目錄的時間戳 + 1 天 TTL 檢查

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x epoch get](/mod/epoch/get.md) | 獲取當前 Unix 時間戳（秒整數） |
| [x epoch ms](/mod/epoch/ms.md) | 獲取當前 Unix 時間戳（毫秒整數，如 1710000000123） |
| [x epoch real](/mod/epoch/real.md) | 獲取當前 Unix 時間戳（秒 + 毫秒小數，如 1710000000.123） |
| [x epoch day](/mod/epoch/day.md) | 獲取當前整數日序號（epoch/86400，同一日內多次調用結果一致） |
| [x epoch river](/mod/epoch/river.md) | 時間之河上的幾個座標 |
| [x epoch minus](/mod/epoch/minus.md) | 計算時間戳差值，支持人類可讀格式輸出 |
| [x epoch now](/mod/epoch/now.md) | 檢查時間戳距今是否在指定範圍內（必須顯式指定 --le 或 --ge） |
| [x epoch store](/mod/epoch/store.md) | 基於 store 目錄的 epoch 文件操作（write / read / is / rm），支持 --store/--fp 路徑覆蓋 |
